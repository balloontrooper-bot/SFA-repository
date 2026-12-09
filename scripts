#!/usr/bin/env python3
"""Pull guild data from a Comlink instance, diff against the last run, write JSON for the site."""
import hashlib, json, os, sys, time, datetime as dt, urllib.request, urllib.error
from pathlib import Path

ROOT = Path(__file__).resolve().parent.parent
DATA = ROOT / "site" / "data"
COMLINK = os.environ.get("COMLINK_URL", "http://localhost:3000").rstrip("/")
ROLES = {2: "Member", 3: "Officer", 4: "Leader"}


def post(path, payload, retries=4):
    body = json.dumps({"payload": payload, "enums": False}).encode()
    for attempt in range(retries):
        try:
            req = urllib.request.Request(COMLINK + path, body, {"Content-Type": "application/json"})
            with urllib.request.urlopen(req, timeout=120) as r:
                return json.load(r)
        except (urllib.error.URLError, TimeoutError) as e:
            if attempt == retries - 1:
                sys.exit(f"Comlink request to {path} failed: {e}")
            time.sleep(3 * (attempt + 1))


def iso(ts):
    """Comlink timestamps are epoch seconds or milliseconds, sometimes strings."""
    try:
        ts = int(ts)
    except (TypeError, ValueError):
        return None
    if ts <= 0:
        return None
    if ts > 10**11:
        ts //= 1000
    return dt.datetime.fromtimestamp(ts, dt.timezone.utc).isoformat()


def pid(raw):  # keep game IDs out of the public JSON
    return hashlib.sha256(str(raw).encode()).hexdigest()[:12]


def fetch_guild(entry):
    guild_id = entry.get("guildId")
    if not guild_id:
        code = str(entry["allyCode"]).replace("-", "")
        if code.strip("0") == "":
            sys.exit("config.json still has the placeholder ally code. Add a real one.")
        guild_id = post("/player", {"allyCode": code})["guildId"]
    g = post("/guild", {"guildId": guild_id, "includeRecentGuildActivityInfo": True})
    return g.get("guild", g)


def main():
    cfg = json.loads((ROOT / "config.json").read_text())
    now = dt.datetime.now(dt.timezone.utc)
    today = now.date().isoformat()

    guilds, members = [], []
    for entry in cfg["guilds"]:
        g = fetch_guild(entry)
        prof = g["profile"]
        gname = prof["name"]
        roster = g.get("member", [])
        guilds.append({
            "name": gname,
            "memberCount": int(prof.get("memberCount", len(roster))),
            "gp": int(prof.get("guildGalacticPower", 0)),
            "levelRequirement": prof.get("levelRequirement"),
            "message": prof.get("externalMessage", ""),
        })
        for m in roster:
            members.append({
                "id": pid(m["playerId"]),
                "name": m.get("playerName", "Unknown"),
                "guild": gname,
                "role": ROLES.get(int(m.get("memberLevel", 2)), "Member"),
                "level": int(m.get("playerLevel", 0)),
                "gp": int(m.get("galacticPower", 0)),
                "joined": iso(m.get("guildJoinTime")),
                "lastActive": iso(m.get("lastActivityTime")),
            })
        time.sleep(1.5)

    members.sort(key=lambda m: -m["gp"])
    latest = {
        "updated": now.isoformat(),
        "alliance": {
            "name": cfg["alliance"]["name"],
            "memberCount": len(members),
            "gp": sum(x["gp"] for x in guilds),
            "guilds": guilds,
        },
        "activeWithinDays": cfg.get("activeWithinDays", 3),
        "quietWithinDays": cfg.get("quietWithinDays", 7),
        "members": members,
    }

    # History: diff against the previous run
    DATA.mkdir(parents=True, exist_ok=True)
    events_path, gp_path, latest_path = DATA / "events.json", DATA / "gp_history.json", DATA / "latest.json"
    events = json.loads(events_path.read_text()) if events_path.exists() else []
    gp_hist = json.loads(gp_path.read_text()) if gp_path.exists() else []

    if latest_path.exists():
        prev = {m["id"]: m for m in json.loads(latest_path.read_text())["members"]}
        cur = {m["id"]: m for m in members}
        new = []
        for i, m in cur.items():
            if i not in prev:
                new.append({"type": "joined", "player": m["name"], "guild": m["guild"]})
            else:
                p = prev[i]
                if p["role"] != m["role"]:
                    new.append({"type": "role", "player": m["name"], "guild": m["guild"],
                                "detail": f'{p["role"]} to {m["role"]}'})
                if p["guild"] != m["guild"]:
                    new.append({"type": "moved", "player": m["name"], "guild": m["guild"],
                                "detail": f'{p["guild"]} to {m["guild"]}'})
        for i, p in prev.items():
            if i not in cur:
                new.append({"type": "left", "player": p["name"], "guild": p["guild"]})
        for e in new:
            e["date"] = today
        events += new
    else:
        events.append({"date": today, "type": "start", "player": "",
                       "detail": f'Tracking began with {len(members)} members'})

    gp_hist = [h for h in gp_hist if h["date"] != today]
    gp_hist.append({"date": today, "gp": latest["alliance"]["gp"], "members": len(members)})

    latest_path.write_text(json.dumps(latest, indent=1))
    events_path.write_text(json.dumps(events, indent=1))
    gp_path.write_text(json.dumps(gp_hist, indent=1))
    (DATA / "config.json").write_text(json.dumps(
        {"alliance": cfg["alliance"], "recruitment": cfg["recruitment"]}, indent=1))
    print(f"Synced {len(members)} members across {len(guilds)} guild(s).")


if __name__ == "__main__":
    main()
