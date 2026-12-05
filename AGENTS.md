# energy-tg-bot — Svitlobot Validator (Home Assistant integration)

Subproject of `homeassistant`. This is the HA custom integration **`svitlobot_validator`** ("Svitlobot
Validator"). It reads @SvitloUkraineBot's posts in the channel `@svitlobot_kyiv_dashkevycha_4` through our bot and checks every
"🔴 … Світло зникло" against the ZHA meter before the inverter
(`sensor.lichilnik_pered_invertorom_napruga`) only; since v0.3.2 the optional `grid_entity` holds back the "grid is
back" post while the inverter hasn't taken the grid. Behaviour is in `README.md`.

**The repo is public: no personal data in it** (same rule as `../meter-bots/`). Real chat/user/bot ids and HA entry ids
live in `../AGENTS.md` («Svitlobot channel check»); here they are named by role. History was rewritten on 2026-11-22 to
drop them; the local branch `private-history` keeps the old history, never push it.

## Shared Home Assistant context

Read `../AGENTS.md` (host, SSH, API token, backups, this integration's ids), `../electricity.md` (grid sensor chain) and
`../grid-load-shedding/AGENTS.md` (the sibling integration this one mirrors: layout, release, Marketplace via WS).

## Telegram

- Bot **@kyiv_dashkevycha_4_svitlo_bot**. Its token is in this entry's data. The bot is an admin in all three chats
  below. It uses `getUpdates` long polling: there must be no webhook, and nothing else may poll this token.
- Chats (ids in `../AGENTS.md`):
  | Chat | Role |
  |---|---|
  | СвітлоБот ⚡ Київ, Дашкевича, 4 (`@svitlobot_kyiv_dashkevycha_4`) | **source and target** since v0.2.1 (2026-11-02, the user's go-ahead): Svitlobot posts here, and so do the verdicts |
  | Тест для світлобота | the target until 2026-11-02, now for manual tests only (switch the target to it first) |
  | `@d4_svitlo_test` | the user's older test channel, unused |
- A bot never receives its own posts. To test, use the `svitlobot_validator.check` service, or have the user post into
  the source channel.
- Svitlobot formats (2026-10): `🔴 HH:MM Світло зникло`, `🟢 HH:MM Світло з'явилося`, `🗓️Графік відключень…`. Only
  "Світло зникло" is checked (the user's choice). History: `https://t.me/s/svitlobot_kyiv_dashkevycha_4`.

## Why (the 2026-10-08 brownout)

At 14:12 Kyiv Svitlobot posted an outage. In fact the meter before the inverter kept reporting 140–185 V. The inverter
(UPS range ≈170–280 V) dropped the grid at ~177 V (`e_elektrika` off 11:12:46–11:32:37 UTC), and the pinger ESP went
dark too. The user then posted by hand "Світло номінально є, але напруга занизька". The ZHA meter
is mains-powered, but ZHA marks such devices unavailable only after ~2 h, so "meter alive" is judged by
`last_reported` ≤ 60 s. (Observed later: ZHA marked it unavailable ~2 min after an outage; the check stays) (it reports every ~7 s).

## Status

- Code and tests are done (`uv run pytest -q`). Version **0.3.4** (2026-12-05, the user's call): a meter reading below
  100 V (`NO_GRID_VOLTAGE`) counts as no grid, like a silent meter, in the verdict, the watch and the history. On
  2026-12-04 07:44 Kyiv the meter sent 19 V once as it lost power, then went unavailable; Svitlobot's post got
  «⚡ Мережа є, але її параметри поза нормою… 19 В». 0.3.3 was docs/strings only; 0.3.2's behaviour: if the grid is back and in range for 10 min
  (`RESTORE_WAIT`) during a brownout/outage watch and Svitlobot hasn't posted «з'явилося», «✅ Мережа повернулась…» goes to
  the channel plus a private note (pinger state); with option `grid_entity` (live: `binary_sensor.e_elektrika`) off,
  only a private note «…інвертор мережу не приймає» (store keys `back_since`, `inverter_note_sent`). v0.3.1: the false alarm is watched too (store key
  `alive_since`), after 2026-11-08: Svitlobot posted at 09:13:44 Kyiv while the grid was back for a minute (185 V), the
  verdict was `false_alarm`, then the grid went for good at ~09:14 and v0.3.0 said nothing. Also since v0.3.1 an in-range voltage is a
  false alarm only if the meter stayed in range since the time in Svitlobot's post (`post_time`, a minute early, ≤ 30 min);
  otherwise it's a just-ended brownout («…були поза нормою»). That morning: 174–184 V from 09:10. v0.3.0: after a reported brownout the meter is watched until Svitlobot's «з'явилося» (v0.3.0, 2026-11-03, the
  user's call). If it goes silent: «🔴 Мережа зникла о HH:MM» + the brownout's range; if it then comes back out of
  range: «⚡ Мережа повернулась…». Store keys `brownout_since` / `outage_since`; sensor attribute `outage_since`.
  v0.2.1 dropped the `same_chat` check: a bot never gets its own posts.
- **Installed on the live HA (2026-10-08)** as a custom repository (Marketplace repo id `1410267100`), entry «Світлобот»
  (created through the config flow REST API). Source and target the main channel (target was the test channel until
  2026-11-02), meter `sensor.lichilnik_pered_invertorom_napruga`, 170–280 V, 60 s.
  170–280 V is a placeholder (the inverter's approximate UPS range from `../electricity.md`); the real limits are on the
  offline voltage relay, and the user will set them in the options flow.
  - Entities: `sensor.svitlobot_last_verdict`, `button.svitlobot_send_test_message`; service `svitlobot_validator.check`.
  - State (offset, brownout flag, last verdict): `.storage/svitlobot_validator.<entry_id>`.
  - **Updating**: release (bump `manifest.json` + `pyproject.toml`), then WS `marketplace/repository/install` with
    `repository: "1410267100"`, `version: "vX.Y.Z"`, then `ha core check` + `ha core restart`.
  - v0.1.0 never polled: Telegram's `timeout` param clashed with `_call`'s HTTP timeout (tests used a fake bot).
    Fixed in v0.1.1, plus `tests/test_telegram.py` against a mocked API.
  - The brownout post's «Від HH:MM напруга коливається в межах …» comes from the **recorder** (`validator.outage_history`:
    first `off` after the last `on` of the grid sensor within 24 h, then the meter's readings since then), not from
    in-memory tracking: a restart re-writes the state with a new `last_changed` (v0.1.3, the user's call).
  - Real outage 2026-10-08 15:26 Kyiv: Svitlobot's post 1608 was checked the same second → `confirmed`, silent. The ZHA
    meter went `unavailable` ~2 min after the grid dropped (faster than the ~2 h I assumed); the 60 s freshness stays.
  - Since v0.1.4 the posts carry no link to the Svitlobot post and don't quote the 170–280 V range ("нижча/вища за
    допустиму" only): the real limits are set on an offline voltage relay that HA can't see (the user's call). The
    range options still decide below/above/within; `post_link` stays a sensor attribute.
  - **Meter only for the verdict** since v0.2.0 (the user's call): `e_elektrika` is the *flat's* view (Deye > 184 V and
    its grid relay on; the meter isn't in that chain), so it doesn't decide a verdict; since v0.3.2 it is `grid_entity`,
    used only for the "grid is back" post. Meter alive + in range →
    false alarm in the channel **plus a private note to the user** (`owner_chat`) with the
    pinger's state (`binary_sensor.esp_svitlobot_pinger_local`): a pinger or Svitlobot glitch isn't the channel's
    business. Meter alive + out of range → brownout post. Meter silent → silent.
  - Brownout start = first out-of-range meter reading after the last normal one (recorder, `unavailable` gaps
    skipped). The "back to normal" summary is sent when Svitlobot posts «Світло з'явилося» (the user's call), with
    "З HH:MM до HH:MM напруга була поза нормою: lo–hi В".
  - **The test button and `check` post into the target, which is the live channel since v0.2.1**: switch the target to
    the test channel first.
  - Verified live 2026-10-08 (target was the test channel then): polling works (offset stored), the test button and
    `check` (→ `false_alarm`) posted there.
- Repo: **friedpuppet/ha-svitlobot-validator** (public, for the Marketplace only; same "personal project" rules and PAT
  `~/.config/github/token-grid-load-shedding` as `../grid-load-shedding/AGENTS.md`).

- **Not doing (2026-12-01, the user's call)**: no watch after `confirmed`, no standalone "voltage out of range"
  alerts. The bot is about whether the grid is there, not its quality. False alarms have mostly stopped since the
  pinger rework. Case: after the 13:21 UTC outage the grid came back at 15:51; from ~16:34 it ran at 250–256 V, the
  flat went dark and Svitlobot stayed silent, so the validator posted nothing.

## Dev

```sh
cd ~/work/claude/homeassistant/energy-tg-bot
uv sync
uv run pytest -q
```
