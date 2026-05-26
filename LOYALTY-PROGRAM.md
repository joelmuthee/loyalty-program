# Loyalty Program — turnkey build + deploy playbook

A **paid add-on** for any catalog on the Nairobi WhatsApp-catalog stack
(`../CATALOG-STANDARDS.md`). Stamp-card / points scheme built entirely from data
the admin already captures on a sale. Locked behind a per-shop flag only the
agency can flip. **Everything needed to drop it into a new catalog is in this
file** — copy the blocks in "Verbatim code", run the "Deploy recipe".

> **Status:** NOT a fleet standard yet. Proven first on
> `nessa-essenceautomations/thriftlux`. Promote into `CATALOG-STANDARDS.md` (as
> an *optional* item) only once it's earning with a paying client.

---

## Go-to-market

- **Upsell, not a launch feature.** Pitch only after a client is ~**3 months**
  active with real sales history (the customer list is empty until buyer phones
  are captured).
- **Pricing:** Ksh 5,000 **one-time unlock** (default). Recurring / bundled
  variants below.
- **Teaser timing:** one flag (`loyalty_unlocked` y/n) shows the teaser from day
  one. To hide the upsell until you're ready, either don't deploy loyalty into
  that catalog yet, or add a second visibility flag.
- **ThriftLux is exempt** — owner is family, gets it free (just unlock it).

---

## Mental model

- **Customers are derived, not stored.** A customer = a phone in the sales
  history. Stamps/points are recomputed from sales every render. No customer
  table, no login.
- **Only redemptions persist.** `available = earned − redeemed`. Earned comes
  from sales; redemptions live in `settings.loyalty.redemptions`, published via
  the existing `/api/bulk`. No drift, no extra storage.
- **Owner-relayed + WhatsApp.** Owner reads progress at the counter, taps a
  per-customer nudge, or bulk-messages everyone reward-ready. Post-sale a
  one-tap WhatsApp thank-you shows updated points. No public points lookup.

### Data fork (thrift vs new-stock)

| | Thrift (one-of-one) | New-stock |
|---|---|---|
| Sale record | `bag.soldTo = { name, phone, salePrice, soldAt }` | `bag.sales[] = { buyerName, buyerPhone, salePrice, qty, soldAt }` |
| One purchase | one sold bag | one `sales[]` entry |
| Customer key | `soldTo.phone` | `sales[].buyerPhone` |
| Reference | `thriftlux` | `ryker-luxury` (swap the `customerLedger` loop, below) |

Customer-key normalisation is mandatory: `String(p).replace(/[^0-9]/g,'')`
(merges `+254 700 333 444` and `254700333444`), require length ≥ 9.

---

## Deploy recipe (do these in order)

Assumes the catalog already has the billing **kill-switch** (`isMaster()` +
`MASTER_TOKEN`). Account ID below is the shared Stawisystems account.

```
ACCOUNT_ID = 58685495706b973821d77208248c66fc
AGENCY_WA  = 254720615606   (number the unlock CTA messages)
```

**0. Prereq — confirm `MASTER_TOKEN` is set on the catalog worker.** If the
catalog has Pause-web in billing, it's set. If not:
```bash
cd <catalog>/worker
echo -n "<the-fleet-master-token>" | npx wrangler secret put MASTER_TOKEN
```
(No trailing newline — pipe with `echo -n`.) The KV binding must be named `BAGS`.

**1. Worker** — paste the two blocks from §A into `worker/src/index.js`, then:
```bash
cd <catalog>/worker
CLOUDFLARE_ACCOUNT_ID=58685495706b973821d77208248c66fc npx wrangler deploy
```

**2. Admin** — into the catalog's admin files:
- `admin.html`: add the nav link, the `#loyaltyDash` section, and the
  `#saleThanksModal` (§B).
- `styles.css`: append the loyalty block (§C).
- `admin.js`: add the gate edits (§D) and paste the LOYALTY block (§E). For a
  **new-stock** catalog, swap `customerLedger` for the new-stock version in §E.
- **Replace** the hardcoded `ThriftLux` / `Venessa` sign-offs in `loyaltyMessage`
  / `thankYouMessage` with the shop's name + owner (or wire to
  `settings.businessName` / `settings.ownerName`). Set `AGENCY_WA` in the CTA.
- **Bump the `?v=` cache-busters** on `admin.js` and `styles.css` in `admin.html`
  (or browsers serve the stale pre-gate script — this WILL bite you).

Then deploy the catalog's Pages project (name + branch vary per project — verify
with `npx wrangler pages deployment list --project-name=<proj>`):
```bash
cd <catalog-root>
CLOUDFLARE_ACCOUNT_ID=58685495706b973821d77208248c66fc \
  npx wrangler pages deploy . --project-name=<proj> --branch=<prod-branch> --commit-dirty=true
```

**3. Billing dashboard** (once per fleet — already done if these buttons exist):
add the functions + buttons from §F to `clients-dashboard/app.js`, then:
```bash
cd clients-dashboard
CLOUDFLARE_ACCOUNT_ID=58685495706b973821d77208248c66fc \
  npx wrangler pages deploy . --project-name=billing --branch=master --commit-dirty=true
```
Set the client's `catalog_api_base` (the worker URL, e.g.
`https://<name>.stawisystems.workers.dev`) in their billing Edit form.

**4. Unlock when paid** — either the 🎁 Unlock button on the client's billing
row, or directly:
```bash
cd <catalog>/worker
npx wrangler kv key put --binding=BAGS loyalty_unlocked 1 --remote   # 0 to re-lock
```

**5. Verify:**
```bash
curl -s https://<worker>.workers.dev/api/bags | grep -o '"loyaltyUnlocked":[a-z]*'
# locked browser check (bump cache-buster shows here):
curl -sL -A "Mozilla/5.0 Chrome/124 Safari/537.36" "https://<domain>/<path>/admin.js?cb=$(date +%s)" | grep -c loyaltyUnlocked
```

---

## Config (owner-facing, in the admin)

- **Mode:** `stamps` (1/purchase) or `spend` (`floor(spend × pointsPerKsh)`).
  Default **stamps** — robust to blank/optional prices (`price === 0` = "on
  request"). Spend mode is unreliable if amounts aren't recorded.
- **threshold:** stamps/points per reward (default 10).
- **pointsPerKsh:** spend mode only (default 0.01 = 1 pt / Ksh 100).
- **rewardLabel:** free text ("a free bag", "20% off").

## Billing-model variants

- **One-time (default):** static flag, flip once.
- **Recurring:** tie unlock to billing payment state (auto-lock on overdue, like the kill-switch).
- **Bundled:** add to monthly fee; unlock while subscription active.

## Gotchas

- **Bump `?v=`** on `admin.js`/`styles.css` in the SAME commit as any JS/CSS
  change, or browsers serve the stale file (shipped this twice and it looked
  unlocked because the pre-gate admin.js stayed cached).
- **No em-dashes in buyer-facing WhatsApp copy** — comma/period. Admin-only UI is exempt.
- **No native `confirm`/`alert`/`prompt` in the shop admin** (fails in WhatsApp/IG
  webviews) — use the in-page modal helpers. The billing dashboard IS exempt.
- **PII note (pre-existing):** public `/api/bags` returns `soldTo`/`sales` +
  `settings` raw, so buyer phones are already public fleet-wide. Redemptions in
  `settings` are consistent with that; flag it if a client cares.
- **List starts empty** until buyer name+phone are saved on Mark-as-sold. Ask the
  owner to stop hitting "Skip" — it also feeds WhatsApp Marketing.

---

# Verbatim code

## §A — Worker (`worker/src/index.js`)

Inside `GET /api/bags`, next to `data.suspended`:
```js
// Paid-feature gate: loyalty program. Own KV key (like "suspended") so the
// owner's /api/bulk publishes can never self-unlock it. Flipped by billing.
data.loyaltyUnlocked = (await env.BAGS.get("loyalty_unlocked")) === "1";
```

New route (copy of `/api/suspend`):
```js
// Billing only: flip the loyalty paid-feature unlock. MASTER_TOKEN gated.
if (request.method === "POST" && path === "/api/loyalty-unlock") {
  if (!isMaster(request, env)) return json({ error: "unauthorized" }, 401);
  let body;
  try { body = await request.json(); } catch { return json({ error: "invalid json" }, 400); }
  const unlocked = !!body.unlocked;
  await env.BAGS.put("loyalty_unlocked", unlocked ? "1" : "0");
  return json({ ok: true, unlocked });
}
```

## §B — Admin HTML (`admin.html`)

Nav link (in the sticky `admin-nav`):
```html
<a href="#loyaltyDash">Loyalty <span class="admin-nav-count" id="navLoyaltyCount"></span></a>
```

Section (place among the dashboards). Set the CTA `wa.me/<AGENCY_WA>`; JS
overwrites the message per shop:
```html
<!-- ====== LOYALTY PROGRAM ====== -->
<section class="dash" id="loyaltyDash">
  <h2 class="dash-title">Loyalty Program</h2>

  <!-- Locked teaser — shown until the feature is unlocked from billing -->
  <div id="loyaltyLocked" class="loyalty-locked" style="display:none;">
    <div class="loyalty-locked-badge">🔒 Premium add-on</div>
    <h3>Turn one-time buyers into regulars</h3>
    <p>Every time you save a buyer's name and phone on a sale, the Loyalty Program builds them a stamp card automatically. See who's close to a reward, redeem in one tap, and send WhatsApp thank-yous with their points. Nothing extra to type, nothing shown on the public site.</p>
    <ul class="loyalty-locked-features">
      <li>Automatic customer list, built from your sales</li>
      <li>Stamps-per-purchase or points-per-spend, your choice</li>
      <li>One-tap WhatsApp thank-you with live points after every sale</li>
      <li>"Reward ready" alerts and bulk WhatsApp nudges</li>
    </ul>
    <div class="loyalty-locked-price">Ksh 5,000 <span>one-time unlock</span></div>
    <a class="btn-admin gold" id="loyaltyUnlockCta" target="_blank" rel="noopener"
       href="https://wa.me/254720615606?text=Hi%2C%20I%27d%20like%20to%20unlock%20the%20Loyalty%20Program%20(Ksh%205%2C000%20one-time).">Unlock the Loyalty Program →</a>
  </div>

  <!-- Unlocked dashboard -->
  <div id="loyaltyUnlocked">
  <p style="font-size:13.5px;color:#4a4540;margin:-8px 0 16px;">
    Reward repeat buyers. Customers build up automatically from the name and phone you save when marking an item sold. Read a customer their progress at the counter, or tap WhatsApp to nudge them. None of this shows on the public site.
  </p>

  <div class="set-form" style="background:#fff;margin-bottom:18px;">
    <div class="field" style="display:flex;align-items:center;gap:10px;">
      <input type="checkbox" id="loyaltyEnabled" style="width:auto;">
      <label for="loyaltyEnabled" style="margin:0;">Loyalty program active</label>
    </div>
    <div class="loyalty-config-grid">
      <div class="field">
        <label>Reward earned by</label>
        <select id="loyaltyMode">
          <option value="stamps">Stamps, one per purchase</option>
          <option value="spend">Points, based on amount spent</option>
        </select>
      </div>
      <div class="field">
        <label id="loyaltyThresholdLabel">Stamps needed for a reward</label>
        <input id="loyaltyThreshold" type="number" min="1" step="1" placeholder="10">
      </div>
      <div class="field" id="loyaltyPpkField">
        <label>Points per Ksh spent</label>
        <input id="loyaltyPpk" type="number" min="0" step="0.001" placeholder="0.01">
        <small style="color:#999;">0.01 = 1 point per Ksh 100 spent</small>
      </div>
      <div class="field">
        <label>The reward</label>
        <input id="loyaltyReward" type="text" placeholder="e.g. a free bag, 20% off">
      </div>
    </div>
    <div class="admin-actions">
      <button class="btn-admin gold" id="loyaltySaveBtn">Save loyalty settings</button>
    </div>
  </div>

  <div class="inv-kpi-grid" id="loyaltyKpiGrid"></div>

  <div class="field" style="margin-top:18px;">
    <label>Customers <small style="font-weight:400;color:#999;">— search by name or phone</small></label>
    <input id="loyaltySearch" type="text" placeholder="Search customers…">
  </div>
  <div class="admin-actions" style="margin:10px 0;">
    <button class="btn-admin gold" id="loyaltyMsgReadyBtn">Message everyone with a reward ready →</button>
  </div>
  <div class="loyalty-list" id="loyaltyList"></div>
  </div><!-- /#loyaltyUnlocked -->
</section>
```

Post-sale thank-you modal (place with the other modals):
```html
<div id="saleThanksModal" class="modal" style="display:none;">
  <div class="modal-card">
    <h3>Sale recorded 🎉</h3>
    <p id="saleThanksMsg" style="color:#4a4540;font-size:14px;line-height:1.5;margin-bottom:16px;"></p>
    <div class="admin-actions" style="margin-top:18px;">
      <button class="btn-admin gold" id="saleThanksSendBtn">Send WhatsApp thank-you →</button>
      <button class="btn-admin" id="saleThanksDoneBtn">Done</button>
    </div>
  </div>
</div>
```

## §C — Admin CSS (`styles.css`)

```css
/* ===== LOYALTY PROGRAM (admin) ===== */
.loyalty-config-grid { display: grid; grid-template-columns: repeat(2, 1fr); gap: 12px; }
.loyalty-list {
  max-height: 540px; overflow-y: auto;
  display: flex; flex-direction: column; gap: 8px;
  padding: 6px; background: var(--bg);
  border: 1px solid rgba(201,169,97,0.25); border-radius: 10px;
  scrollbar-width: thin; scrollbar-color: var(--gold) var(--bg);
}
.loyalty-list::-webkit-scrollbar { width: 9px; }
.loyalty-list::-webkit-scrollbar-track { background: var(--bg); border-radius: 4px; }
.loyalty-list::-webkit-scrollbar-thumb { background: var(--gold); border-radius: 4px; }
.loyalty-list::-webkit-scrollbar-thumb:hover { background: var(--gold-deep); }
.loyalty-row {
  display: grid; grid-template-columns: 1fr auto; gap: 8px 14px; align-items: center;
  background: #fff; border: 1px solid rgba(0,0,0,0.06); border-radius: 9px; padding: 11px 14px;
}
.loyalty-row.ready { border-color: var(--gold); box-shadow: inset 0 0 0 1px var(--gold); }
.loyalty-row-main { min-width: 0; }
.loyalty-row-name { font-weight: 600; font-size: 14.5px; color: var(--ink); }
.loyalty-row-sub { font-size: 12px; color: var(--ink-faint); margin-top: 2px; }
.loyalty-row-progress { margin-top: 7px; max-width: 340px; }
.loyalty-prog-meta { font-size: 11.5px; color: var(--ink-soft); margin-bottom: 3px; display: flex; justify-content: space-between; gap: 10px; }
.loyalty-bar-track { height: 7px; background: rgba(201,169,97,0.18); border-radius: 4px; overflow: hidden; }
.loyalty-bar-fill { height: 100%; background: var(--gold); border-radius: 4px; transition: width 0.3s ease; }
.loyalty-row-actions { display: flex; gap: 6px; flex-shrink: 0; }
.loyalty-row-actions .btn-admin { padding: 6px 12px; font-size: 12.5px; }
.loyalty-ready-badge {
  display: inline-block; background: var(--gold); color: #0d0d0d;
  font-size: 10.5px; font-weight: 700; letter-spacing: 0.04em; text-transform: uppercase;
  padding: 2px 8px; border-radius: 20px; margin-left: 8px; vertical-align: middle;
}
@media (max-width: 600px) {
  .loyalty-config-grid { grid-template-columns: 1fr; }
  .loyalty-row { grid-template-columns: 1fr; }
  .loyalty-row-progress { max-width: none; }
  .loyalty-row-actions { flex-wrap: wrap; }
  .loyalty-row-actions .btn-admin { flex: 1; }
  .loyalty-locked { padding: 22px 16px; }
  .loyalty-locked h3 { font-size: 19px; }
  .loyalty-locked-price { font-size: 23px; }
  .loyalty-locked .btn-admin { display: flex; width: 100%; padding: 13px 16px; font-size: 14.5px; }
}
/* Locked teaser (paid-feature paywall) */
.loyalty-locked {
  background: linear-gradient(160deg, #fffdf8, #fbf4e6);
  border: 1px solid var(--gold); border-radius: 14px;
  padding: 26px 24px; text-align: center; max-width: 560px; margin: 4px auto;
}
.loyalty-locked-badge {
  display: inline-block; background: var(--ink); color: var(--gold-light);
  font-size: 11px; font-weight: 700; letter-spacing: 0.08em; text-transform: uppercase;
  padding: 5px 12px; border-radius: 20px; margin-bottom: 14px;
}
.loyalty-locked h3 { font-size: 21px; color: var(--ink); margin: 0 0 10px; }
.loyalty-locked > p { font-size: 13.5px; color: var(--ink-soft); line-height: 1.55; margin: 0 auto 16px; max-width: 460px; }
.loyalty-locked-features { list-style: none; padding: 0; margin: 0 auto 20px; max-width: 420px; text-align: left; display: grid; gap: 8px; }
.loyalty-locked-features li { font-size: 13.5px; color: var(--ink-soft); padding-left: 26px; position: relative; }
.loyalty-locked-features li::before { content: "✓"; position: absolute; left: 0; top: 0; color: var(--gold-deep); font-weight: 700; }
.loyalty-locked-price { font-size: 26px; font-weight: 800; color: var(--ink); margin-bottom: 18px; }
.loyalty-locked-price span { display: block; font-size: 12px; font-weight: 500; color: var(--ink-faint); letter-spacing: 0.04em; text-transform: uppercase; margin-top: 2px; }
/* CTA is an <a>, not a <button> — force button-box behaviour and kill the link underline */
.loyalty-locked .btn-admin { display: inline-flex; align-items: center; justify-content: center; gap: 6px; text-decoration: none; text-align: center; line-height: 1.3; font-size: 15px; padding: 12px 26px; max-width: 100%; }
```
> Uses CSS vars `--bg --bg-card --ink --ink-soft --ink-faint --gold --gold-deep --gold-light`. If the target catalog uses different var names, remap.

## §D — Admin gate edits (`admin.js`)

```js
// module global, near `let settings = {}`:
let loyaltyUnlocked = false;

// in loadData() and in apiMutateAndPublish(), where settings is assigned:
loyaltyUnlocked = !!json.loyaltyUnlocked;

// in renderAll():
renderLoyalty();

// in commitSold(), where the buyer is saved (thrift example):
if (withBuyer && soldBag?.soldTo?.phone) { sendBuyerToGHL(soldBag); if (loyaltyUnlocked) openSaleThanks(soldBag); }
```
Requires existing helpers: `escapeHtml`, `fmtKsh`, `relTime`, `salePrice(b)`,
`showToast`, `confirmAction(msg, okLabel)`, `apiMutateAndPublish(fn)`. All ship
in the standard catalog admin.

## §E — Admin LOYALTY block (`admin.js`)

> Hardcoded `ThriftLux`/`Venessa` in `loyaltyMessage`/`thankYouMessage` and the
> `254720615606` agency number in `renderLoyalty` — change per shop/agency.
> For a **new-stock** catalog, replace `customerLedger` with the new-stock
> version that follows.

```js
// ==================== LOYALTY PROGRAM ====================
// Customers are derived from sold items grouped by buyer phone — there's no
// separate customer store. Earned stamps/points are a pure function of sales,
// so only redemptions are persisted (settings.loyalty.redemptions); available
// = earned - redeemed, keeping sales the single source of truth.
const DEFAULT_LOYALTY = { enabled: true, mode: 'stamps', threshold: 10, pointsPerKsh: 0.01, rewardLabel: 'a free bag' };
let loyaltyQuery = '';

function loyaltyConf() {
  const l = settings.loyalty || {};
  return {
    enabled: l.enabled !== false,
    mode: l.mode === 'spend' ? 'spend' : 'stamps',
    threshold: Number(l.threshold) > 0 ? Number(l.threshold) : DEFAULT_LOYALTY.threshold,
    pointsPerKsh: Number(l.pointsPerKsh) > 0 ? Number(l.pointsPerKsh) : DEFAULT_LOYALTY.pointsPerKsh,
    rewardLabel: (l.rewardLabel || '').trim() || DEFAULT_LOYALTY.rewardLabel,
    redemptions: Array.isArray(l.redemptions) ? l.redemptions : [],
  };
}
const phoneKey = p => String(p == null ? '' : p).replace(/[^0-9]/g, '');

// THRIFT variant — group sold bags by soldTo.phone:
function customerLedger() {
  const map = new Map();
  for (const b of bags) {
    const s = b.soldTo;
    if (!s || !s.phone) continue;
    const phone = phoneKey(s.phone);
    if (phone.length < 9) continue;
    let c = map.get(phone);
    if (!c) { c = { phone, name: s.name || '', purchases: [], spend: 0, lastAt: 0 }; map.set(phone, c); }
    c.purchases.push({ bagName: b.name, price: salePrice(b), at: s.soldAt });
    c.spend += salePrice(b);
    const at = s.soldAt ? new Date(s.soldAt).getTime() : 0;
    if (at >= c.lastAt) { c.lastAt = at; if (s.name) c.name = s.name; }
  }
  return [...map.values()];
}

function loyaltyStatus(c, conf) {
  const earned = conf.mode === 'spend' ? Math.floor(c.spend * conf.pointsPerKsh) : c.purchases.length;
  const redeemed = conf.redemptions
    .filter(r => phoneKey(r.phone) === c.phone)
    .reduce((sum, r) => sum + (Number(r.cost) || 0), 0);
  const available = Math.max(0, earned - redeemed);
  return {
    earned, redeemed, available,
    ready: Math.floor(available / conf.threshold),
    progress: available % conf.threshold,
    threshold: conf.threshold,
    unit: conf.mode === 'spend' ? 'points' : 'stamps',
  };
}

function loyaltyMessage(c, conf, st) {
  const first = (c.name || 'there').split(' ')[0];
  let msg = `Hi ${first}! `;
  if (st.ready >= 1) {
    msg += `Good news, you've earned ${conf.rewardLabel} on your loyalty card. Claim it on your next visit 💛`;
  } else if (conf.mode === 'spend') {
    msg += `You're at ${st.progress} of ${conf.threshold} points on your loyalty card. A little more and you unlock ${conf.rewardLabel} 💛`;
  } else {
    const remaining = conf.threshold - st.progress;
    msg += `You've collected ${st.progress} of ${conf.threshold} stamps. ${remaining} more and ${conf.rewardLabel} is yours 💛`;
  }
  return msg + `\n— <SHOP NAME>`;
}

function syncLoyaltyModeUI(mode) {
  const ppk = document.getElementById('loyaltyPpkField');
  const lbl = document.getElementById('loyaltyThresholdLabel');
  if (ppk) ppk.style.display = mode === 'spend' ? '' : 'none';
  if (lbl) lbl.textContent = mode === 'spend' ? 'Points needed for a reward' : 'Stamps needed for a reward';
}

function renderLoyalty() {
  // Paid-feature gate: show the teaser until billing flips loyalty_unlocked.
  const locked = !loyaltyUnlocked;
  const lockedEl = document.getElementById('loyaltyLocked');
  const unlockedEl = document.getElementById('loyaltyUnlocked');
  if (lockedEl) lockedEl.style.display = locked ? '' : 'none';
  if (unlockedEl) unlockedEl.style.display = locked ? 'none' : '';
  const navLock = document.getElementById('navLoyaltyCount');
  if (locked) {
    if (navLock) navLock.textContent = '🔒';
    // Build the unlock-request message from this shop's own settings so the
    // agency can tell exactly who/which site is asking.
    const cta = document.getElementById('loyaltyUnlockCta');
    if (cta) {
      const biz = (settings.businessName || 'my shop').trim();
      const owner = (settings.ownerName || '').trim();
      const who = owner ? `${biz} (${owner})` : biz;
      const site = location.host + location.pathname.replace(/\/admin(\.html)?$/i, '/');
      const text = `Hi, I'd like to unlock the Loyalty Program (Ksh 5,000 one-time) for ${who}. Site: ${site}`;
      cta.href = `https://wa.me/254720615606?text=${encodeURIComponent(text)}`;
    }
    return;
  }

  const conf = loyaltyConf();
  const setVal = (id, v) => { const el = document.getElementById(id); if (el && document.activeElement !== el) el.value = v; };
  const enabledEl = document.getElementById('loyaltyEnabled');
  if (enabledEl && document.activeElement !== enabledEl) enabledEl.checked = conf.enabled;
  const modeEl = document.getElementById('loyaltyMode');
  if (modeEl && document.activeElement !== modeEl) modeEl.value = conf.mode;
  setVal('loyaltyThreshold', conf.threshold);
  setVal('loyaltyPpk', conf.pointsPerKsh);
  setVal('loyaltyReward', conf.rewardLabel);
  syncLoyaltyModeUI(modeEl ? modeEl.value : conf.mode);

  const withStatus = customerLedger().map(c => ({ c, st: loyaltyStatus(c, conf) }));
  const total = withStatus.length;
  const repeat = withStatus.filter(x => x.c.purchases.length >= 2).length;
  const readyCount = withStatus.filter(x => x.st.ready >= 1).length;

  const nav = document.getElementById('navLoyaltyCount'); if (nav) nav.textContent = total || '';

  const kpi = document.getElementById('loyaltyKpiGrid');
  if (kpi) kpi.innerHTML = `
    <div class="inv-kpi"><div class="inv-kpi-label">Customers</div><div class="inv-kpi-val">${total}</div><div class="inv-kpi-sub">${repeat} repeat buyer${repeat === 1 ? '' : 's'}</div></div>
    <div class="inv-kpi success"><div class="inv-kpi-label">Rewards ready</div><div class="inv-kpi-val">${readyCount}</div><div class="inv-kpi-sub">can claim now</div></div>
    <div class="inv-kpi"><div class="inv-kpi-label">Redeemed</div><div class="inv-kpi-val">${conf.redemptions.length}</div><div class="inv-kpi-sub">rewards given all-time</div></div>
    <div class="inv-kpi"><div class="inv-kpi-label">Reward</div><div class="inv-kpi-val" style="font-size:15px;line-height:1.35;">${escapeHtml(conf.rewardLabel)}</div><div class="inv-kpi-sub">${conf.threshold} ${conf.mode === 'spend' ? 'points' : 'stamps'} each</div></div>
  `;

  const list = document.getElementById('loyaltyList');
  if (!list) return;
  if (!total) {
    list.innerHTML = '<p style="font-size:13px;color:#999;padding:14px;">No customers yet. Save a buyer\'s name and phone when you mark an item sold and they\'ll appear here.</p>';
    return;
  }
  const q = loyaltyQuery.toLowerCase();
  const rows = withStatus
    .filter(({ c }) => !q || (c.name || '').toLowerCase().includes(q) || c.phone.includes(q))
    .sort((a, b) => (b.st.ready - a.st.ready) || (b.c.lastAt - a.c.lastAt));
  if (!rows.length) {
    list.innerHTML = '<p style="font-size:13px;color:#999;padding:14px;">No customers match your search.</p>';
    return;
  }
  list.innerHTML = rows.map(({ c, st }) => {
    const ready = st.ready >= 1;
    const pct = ready ? 100 : Math.min(100, Math.round((st.progress / conf.threshold) * 100));
    const badge = ready ? `<span class="loyalty-ready-badge">Reward ready${st.ready > 1 ? ' ×' + st.ready : ''}</span>` : '';
    const progLine = ready
      ? `<span>Can claim ${escapeHtml(conf.rewardLabel)}</span><span>${st.available} ${st.unit}</span>`
      : `<span>${st.progress} / ${conf.threshold} ${st.unit}</span><span>${conf.threshold - st.progress} to go</span>`;
    return `
      <div class="loyalty-row ${ready ? 'ready' : ''}">
        <div class="loyalty-row-main">
          <div class="loyalty-row-name">${escapeHtml(c.name || 'Unnamed buyer')}${badge}</div>
          <div class="loyalty-row-sub">${escapeHtml(c.phone)} · ${c.purchases.length} purchase${c.purchases.length === 1 ? '' : 's'} · ${fmtKsh(c.spend)} spent · last ${relTime(new Date(c.lastAt).toISOString())}</div>
          <div class="loyalty-row-progress">
            <div class="loyalty-prog-meta">${progLine}</div>
            <div class="loyalty-bar-track"><div class="loyalty-bar-fill" style="width:${pct}%"></div></div>
          </div>
        </div>
        <div class="loyalty-row-actions">
          <button class="btn-admin" onclick="loyaltyNudge('${c.phone}')">WhatsApp</button>
          ${ready ? `<button class="btn-admin gold" onclick="loyaltyRedeem('${c.phone}')">Redeem</button>` : ''}
        </div>
      </div>`;
  }).join('');
}

async function saveLoyaltyConfig() {
  const mode = document.getElementById('loyaltyMode').value === 'spend' ? 'spend' : 'stamps';
  const threshold = parseInt(document.getElementById('loyaltyThreshold').value, 10);
  const ppk = parseFloat(document.getElementById('loyaltyPpk').value);
  const reward = document.getElementById('loyaltyReward').value.trim();
  const enabled = document.getElementById('loyaltyEnabled').checked;
  if (!(threshold > 0)) { showToast('Reward threshold must be a positive whole number.'); return; }
  try {
    await apiMutateAndPublish(() => {
      const prev = settings.loyalty || {};
      settings.loyalty = {
        enabled, mode, threshold,
        pointsPerKsh: ppk > 0 ? ppk : DEFAULT_LOYALTY.pointsPerKsh,
        rewardLabel: reward || DEFAULT_LOYALTY.rewardLabel,
        redemptions: Array.isArray(prev.redemptions) ? prev.redemptions : [],
      };
    });
    renderLoyalty();
    showToast('Loyalty settings saved.');
  } catch (err) { showToast('Sync failed: ' + err.message); }
}

window.loyaltyNudge = (phone) => {
  const conf = loyaltyConf();
  const c = customerLedger().find(x => x.phone === phone);
  if (!c) return;
  window.open(`https://wa.me/${phone}?text=${encodeURIComponent(loyaltyMessage(c, conf, loyaltyStatus(c, conf)))}`, '_blank');
};

window.loyaltyRedeem = async (phone) => {
  const conf = loyaltyConf();
  const c = customerLedger().find(x => x.phone === phone);
  if (!c) return;
  const st = loyaltyStatus(c, conf);
  if (st.ready < 1) { showToast('Not enough ' + st.unit + ' to redeem yet.'); return; }
  if (!await confirmAction(`Redeem ${conf.rewardLabel} for ${c.name || phone}? This uses ${conf.threshold} ${st.unit}.`, 'Redeem')) return;
  try {
    await apiMutateAndPublish(() => {
      if (!settings.loyalty || typeof settings.loyalty !== 'object') settings.loyalty = {};
      if (!Array.isArray(settings.loyalty.redemptions)) settings.loyalty.redemptions = [];
      settings.loyalty.redemptions.push({
        phone, name: c.name || '', at: new Date().toISOString(),
        mode: conf.mode, cost: conf.threshold, rewardLabel: conf.rewardLabel,
      });
    });
    renderLoyalty();
    showToast('Reward redeemed for ' + (c.name || phone) + '.');
  } catch (err) { showToast('Sync failed: ' + err.message); }
};

document.getElementById('loyaltySaveBtn')?.addEventListener('click', saveLoyaltyConfig);
document.getElementById('loyaltyMode')?.addEventListener('change', e => syncLoyaltyModeUI(e.target.value));
(() => {
  const ls = document.getElementById('loyaltySearch');
  if (!ls) return;
  let t;
  ls.addEventListener('input', () => { clearTimeout(t); t = setTimeout(() => { loyaltyQuery = ls.value.trim(); renderLoyalty(); }, 160); });
})();
document.getElementById('loyaltyMsgReadyBtn')?.addEventListener('click', () => {
  const conf = loyaltyConf();
  const ready = customerLedger().map(c => ({ c, st: loyaltyStatus(c, conf) })).filter(x => x.st.ready >= 1);
  if (!ready.length) { showToast('No customers have a reward ready.'); return; }
  showToast(`Opening ${ready.length} WhatsApp tab${ready.length === 1 ? '' : 's'}…`);
  ready.forEach(({ c }, i) => setTimeout(() => {
    window.open(`https://wa.me/${c.phone}?text=${encodeURIComponent(loyaltyMessage(c, conf, loyaltyStatus(c, conf)))}`, '_blank');
  }, i * 700));
});

// ---- Post-sale thank-you (offered right after a sale with buyer details) ----
let pendingThanks = null;
const saleThanksModal = document.getElementById('saleThanksModal');

function thankYouMessage(bag, c, conf, st) {
  const first = (c.name || 'there').split(' ')[0];
  let msg = `Hi ${first}! Thank you for shopping with us 💛`;
  if (bag?.name) msg += ` Enjoy your ${bag.name}.`;
  if (conf.enabled) {
    if (st.ready >= 1) {
      msg += `\n\nGreat news, you've now earned ${conf.rewardLabel}! Claim it on your next visit.`;
    } else if (conf.mode === 'spend') {
      msg += `\n\nYou now have ${st.available} points on your loyalty card. A little more and you unlock ${conf.rewardLabel}.`;
    } else {
      const remaining = conf.threshold - st.progress;
      msg += `\n\nYou now have ${st.available} stamp${st.available === 1 ? '' : 's'} on your loyalty card. ${remaining} more and ${conf.rewardLabel} is yours.`;
    }
  }
  return msg + `\n— <SHOP NAME>`;
}

function openSaleThanks(bag) {
  const phone = phoneKey(bag.soldTo?.phone);
  if (phone.length < 9) return;
  const conf = loyaltyConf();
  const c = customerLedger().find(x => x.phone === phone) || { phone, name: bag.soldTo.name || '', purchases: [], spend: 0 };
  const st = loyaltyStatus(c, conf);
  pendingThanks = { bag, c, conf, st };
  const first = escapeHtml((c.name || 'the buyer').split(' ')[0]);
  let summary;
  if (!conf.enabled) {
    summary = 'Loyalty is currently off, the message will just be a thank-you.';
  } else if (st.ready >= 1) {
    summary = `${first} has now earned <strong>${escapeHtml(conf.rewardLabel)}</strong> (${st.available} ${st.unit}).`;
  } else {
    summary = `${first} now has <strong>${st.available} ${st.unit}</strong>, ${conf.threshold - st.progress} more to ${escapeHtml(conf.rewardLabel)}.`;
  }
  document.getElementById('saleThanksMsg').innerHTML =
    `Send ${first} a quick thank-you and their loyalty update?<br><br>${summary}`;
  if (saleThanksModal) saleThanksModal.style.display = 'flex';
}
function closeSaleThanks() { if (saleThanksModal) saleThanksModal.style.display = 'none'; pendingThanks = null; }

document.getElementById('saleThanksSendBtn')?.addEventListener('click', () => {
  if (!pendingThanks) return;
  const { bag, c, conf, st } = pendingThanks;
  window.open(`https://wa.me/${c.phone}?text=${encodeURIComponent(thankYouMessage(bag, c, conf, st))}`, '_blank');
  closeSaleThanks();
});
document.getElementById('saleThanksDoneBtn')?.addEventListener('click', closeSaleThanks);
saleThanksModal?.addEventListener('click', e => { if (e.target === saleThanksModal) closeSaleThanks(); });
```

**New-stock `customerLedger`** (replace the thrift one above; one purchase = one
`sales[]` entry):
```js
function customerLedger() {
  const map = new Map();
  for (const it of bags) {
    for (const s of (it.sales || [])) {
      if (!s.buyerPhone) continue;
      const phone = phoneKey(s.buyerPhone);
      if (phone.length < 9) continue;
      let c = map.get(phone);
      if (!c) { c = { phone, name: s.buyerName || '', purchases: [], spend: 0, lastAt: 0 }; map.set(phone, c); }
      const paid = Number(s.salePrice ?? it.price ?? 0) * (Number(s.qty) || 1);
      c.purchases.push({ bagName: it.name, price: paid, at: s.soldAt });
      c.spend += paid;
      const at = s.soldAt ? new Date(s.soldAt).getTime() : 0;
      if (at >= c.lastAt) { c.lastAt = at; if (s.buyerName) c.name = s.buyerName; }
    }
  }
  return [...map.values()];
}
```
(Also call `openSaleThanks` from the new-stock `recordSale` path instead of `commitSold`, gated on `loyaltyUnlocked` and a captured `buyerPhone`.)

## §F — Billing dashboard (`clients-dashboard/app.js`)

Functions (near `catalogSuspend`):
```js
// Loyalty paid-feature unlock — same browser→catalog-worker path as catalogSuspend
// (worker→worker on a same-zone *.workers.dev is blocked by CF error 1042).
async function catalogLoyaltyUnlock(client, unlocked) {
  if (!client || !client.catalog_api_base) return;
  const token = await getCatalogToken();
  const res = await fetch(`${client.catalog_api_base.replace(/\/+$/, '')}/api/loyalty-unlock`, {
    method: 'POST',
    headers: { Authorization: `Bearer ${token}`, 'Content-Type': 'application/json' },
    body: JSON.stringify({ unlocked: !!unlocked }),
  });
  if (!res.ok) throw new Error(`Loyalty ${unlocked ? 'unlock' : 'lock'} failed (HTTP ${res.status})`);
}

window.unlockLoyalty = async function (id) {
  const c = state.clients.find((x) => x.id === id);
  if (!c || !c.catalog_api_base) return;
  if (!confirm(`Unlock the Loyalty Program for ${c.name}?\n\nTheir shop admin switches from the locked teaser to the full Loyalty dashboard. Use this once they've paid the Ksh 5,000 one-time fee.`)) return;
  try { await catalogLoyaltyUnlock(c, true); toast(`${c.name}: Loyalty Program unlocked`); }
  catch (err) { toast(err.message, 'error'); }
};

window.lockLoyalty = async function (id) {
  const c = state.clients.find((x) => x.id === id);
  if (!c || !c.catalog_api_base) return;
  if (!confirm(`Re-lock the Loyalty Program for ${c.name}?\n\nTheir admin goes back to the locked teaser. Only do this to correct a mistake.`)) return;
  try { await catalogLoyaltyUnlock(c, false); toast(`${c.name}: Loyalty Program locked`); }
  catch (err) { toast(err.message, 'error'); }
};
```

Buttons (on each catalog client's action row, where `catalog_api_base` is set):
```js
${c.catalog_api_base
  ? `<button class="btn-sm" onclick="unlockLoyalty(${c.id})" title="Unlock the paid Loyalty Program in their shop admin">🎁 Unlock loyalty</button><button class="btn-sm" onclick="lockLoyalty(${c.id})" title="Re-lock the Loyalty Program (correction only)">Lock</button>`
  : ''}
```

---

## Reference implementation

`nessa-essenceautomations/thriftlux` (live `nessa.co.ke/thriftlux`):
worker `worker/src/index.js`, admin `admin.js` / `admin.html` / `styles.css`;
billing in `clients-dashboard/app.js`. Worker `thriftlux-api`, Pages project
`nessa` (branch `main`), billing Pages project `billing` (branch `master`).
