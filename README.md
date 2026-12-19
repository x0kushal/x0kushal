#!/usr/bin/env python3
"""
github_hacker_profile.py  --  hacking-themed GitHub profile studio (single file)

Everything lives in THIS file: the Flask app, the Pillow avatar processor, the
scroll-based website template, the animated SVG templates, the README template,
your editable PROFILE_CONFIG (top of file) and your saved avatar (bottom of file).

----------------------------------------------------------------------------
SETUP GUIDE
----------------------------------------------------------------------------
1) OPEN IN VS CODE AND RUN
   Windows (PowerShell, inside the folder that holds this file):
       py -m pip install flask pillow
       py github_hacker_profile.py
   macOS / Linux (Terminal):
       python3 -m pip install flask pillow
       python3 github_hacker_profile.py
   Then open http://127.0.0.1:5000  (it also opens automatically).
   Options:  --port 5001   --no-browser   --export [FOLDER]

2) EDIT YOUR CONTENT (two ways)
   a) Manually: edit the PROFILE_CONFIG dictionary at the very top of this file
      (name, username, projects, skills, timeline, theme colours ...).
   b) In the browser: open /edit, change anything, upload a photo, press
      "Save to github_hacker_profile.py". The file is rewritten atomically
      (validated with ast.literal_eval + compile first). If the file is
      read-only, use the "Download updated .py" fallback button instead.

3) DEPLOY THE FULL WEBSITE  ->  USERNAME.github.io
   Create a PUBLIC repo named exactly  USERNAME.github.io , upload the exported
   index.html to the repo root, then:
       Settings -> Pages -> Build and deployment -> Deploy from a branch
       -> Branch: main , folder: / (root) -> Save
   Your site appears at https://USERNAME.github.io after a minute or two.

4) DEPLOY THE PROFILE README  ->  USERNAME/USERNAME
   Create a PUBLIC repo named exactly  USERNAME  (same as your username), then
   upload README.md, assets/hero-terminal.svg and assets/scanline-divider.svg
   (keep the assets/ folder). GitHub shows README.md on your profile page.
   The "GitHub Export Pack (.zip)" on /edit contains all of these ready to go.

5) UPDATING LATER
   After editing in /edit, export again and run a quick:
       git add . && git commit -m "update profile" && git push
   in each repo - GitHub Pages and the profile README refresh automatically.

NOTE ON THE ROUND AVATAR: the circular picture at the top-left of your GitHub
account is NOT controlled by this tool. Change it at
GitHub -> Settings -> Public profile -> Profile picture.
The processed photo here appears inside the website and inside hero-terminal.svg.
----------------------------------------------------------------------------
"""

# === PROFILE_CONFIG_START ===
PROFILE_CONFIG = {
    'name': 'YOUR_NAME',
    'username': 'YOUR_USERNAME',
    'role': 'Security Engineer / Full-Stack Hacker',
    'typing_lines': ['building secure things in the dark',
                     'breaking my own code before others do',
                     'coffee --strong | ship --fast'],
    'bio': ['I build tools, automate the boring parts and poke at systems to see how they work.',
            'Open source enthusiast. Terminal native. Always learning something new.'],
    'location': 'Your City, Country',
    'timezone': 'UTC+00:00',
    'email': 'you@example.com',
    'github_url': '',
    'pages_url': '',
    'links': [{'label': 'GitHub', 'url': 'https://github.com/YOUR_USERNAME'},
              {'label': 'LinkedIn', 'url': 'https://linkedin.com/in/YOUR_USERNAME'},
              {'label': 'Blog', 'url': 'https://YOUR_USERNAME.github.io'}],
    'avatar_plate': 'original-dark-grade',
    'theme': {'preset': 'matrix-green',
              'bg': '#000000',
              'surface': '#040705',
              'panel': '#080d09',
              'border': '#12330a',
              'text': '#c9d1d9',
              'accent': '#00ff41',
              'scanlines': True,
              'scan_opacity': 0.12,
              'glow': True,
              'speed': 'normal'},
    'projects': [{'name': 'ghost-scanner',
                  'stack': 'Python, asyncio, nmap',
                  'description': 'Async network recon toolkit with clean JSON reports and plugin support.',
                  'github_url': 'https://github.com/YOUR_USERNAME/ghost-scanner',
                  'live_url': '',
                  'status': 'active'},
                 {'name': 'vault-cli',
                  'stack': 'Rust, age, SQLite',
                  'description': 'Tiny offline-first secrets manager for the terminal.',
                  'github_url': 'https://github.com/YOUR_USERNAME/vault-cli',
                  'live_url': '',
                  'status': 'stable'},
                 {'name': 'packet-lens',
                  'stack': 'TypeScript, WebAssembly',
                  'description': 'In-browser packet capture viewer that never leaves your machine.',
                  'github_url': 'https://github.com/YOUR_USERNAME/packet-lens',
                  'live_url': 'https://YOUR_USERNAME.github.io/packet-lens',
                  'status': 'wip'},
                 {'name': 'dotfiles',
                  'stack': 'bash, nvim, tmux',
                  'description': 'My terminal setup, reproducible in one command.',
                  'github_url': 'https://github.com/YOUR_USERNAME/dotfiles',
                  'live_url': '',
                  'status': 'stable'}],
    'skills': [{'name': 'Python', 'level': 90},
               {'name': 'Linux / Bash', 'level': 85},
               {'name': 'Networking', 'level': 75},
               {'name': 'JavaScript', 'level': 70},
               {'name': 'Rust', 'level': 50},
               {'name': 'Reverse Engineering', 'level': 40}],
    'timeline': [{'date': '2026',
                  'title': 'Shipped ghost-scanner v1.0',
                  'detail': 'First stable release with plugin API and JSON reporting.'},
                 {'date': '2025',
                  'title': 'Joined a security team',
                  'detail': 'Started doing red-team engagements and internal tooling.'},
                 {'date': '2024',
                  'title': 'First open-source contribution merged',
                  'detail': 'Fixed a parser bug in a popular CLI tool.'},
                 {'date': '2023',
                  'title': 'git init',
                  'detail': 'Created my GitHub account and wrote my first script.'}],
}
# === PROFILE_CONFIG_END ===

import argparse
import ast
import base64
import copy
import html
import io
import json
import os
import pprint
import random
import re
import sys
import threading
import webbrowser
import zipfile
from pathlib import Path

from flask import Flask, Response, jsonify, request
from PIL import Image, ImageDraw, ImageEnhance, ImageFont, ImageOps

SELF = Path(__file__).resolve()
CFG_START = "# === PROFILE_" + "CONFIG_START ==="
CFG_END = "# === PROFILE_" + "CONFIG_END ==="
AV_START = "# === AVATAR_" + "DATA_START ==="
AV_END = "# === AVATAR_" + "DATA_END ==="

MONO = 'ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace'
PRESETS = {
    "matrix-green": "#00ff41",
    "cyber-amber": "#ffb000",
    "ice-cyan": "#00e5ff",
    "red-team": "#ff3b30",
}
PLATES = ("original-dark-grade", "crt-monochrome-duotone", "ascii-portrait-plate")
SPEEDS = ("subtle", "normal", "snappy")
HEX_RE = re.compile(r"^#[0-9a-fA-F]{6}$")
DEFAULT_CFG = copy.deepcopy(PROFILE_CONFIG)


# ----------------------------------------------------------------------------
# small helpers
# ----------------------------------------------------------------------------
def esc(s):
    return html.escape("" if s is None else str(s), quote=True)


def _rgb(h):
    h = h.lstrip("#")
    return tuple(int(h[i:i + 2], 16) for i in (0, 2, 4))


def mix(a, b, t):
    """Blend colour a towards b by t (0..1)."""
    ra, rb = _rgb(a), _rgb(b)
    return "#%02x%02x%02x" % tuple(round(x * (1 - t) + y * t) for x, y in zip(ra, rb))


def border_for(accent, bg="#000000"):
    return mix(accent, bg, 0.78)


def safe_url(u):
    u = (u or "").strip()
    return u if re.match(r"^(https?://|mailto:)", u, re.I) else ""


def trunc(s, n):
    s = " ".join(str(s).split())
    return s if len(s) <= n else s[: n - 1] + "\u2026"


def one(v, n=300):
    return " ".join(str(v if v is not None else "").split())[:n]


def md(s):
    return html.escape(one(s, 400), quote=False).replace("|", "\\|")


# ----------------------------------------------------------------------------
# config validation
# ----------------------------------------------------------------------------
def clean_config(raw, base=None):
    base = base or DEFAULT_CFG
    raw = raw if isinstance(raw, dict) else {}
    out = {}
    for k in ("name", "username", "role", "location", "timezone", "email", "github_url", "pages_url"):
        out[k] = one(raw.get(k, base.get(k, "")), 200)
    out["username"] = re.sub(r"[^A-Za-z0-9_-]", "", out["username"]) or "YOUR_USERNAME"
    out["name"] = out["name"] or "YOUR_NAME"

    def lines(key, limit, width):
        v = raw.get(key, base.get(key, []))
        v = v if isinstance(v, list) else []
        return [one(x, width) for x in v if one(x, width)][:limit]

    out["typing_lines"] = lines("typing_lines", 12, 120) or ["hello, world"]
    out["bio"] = lines("bio", 12, 400)
    links = raw.get("links", base.get("links", []))
    out["links"] = []
    for it in (links if isinstance(links, list) else [])[:12]:
        if isinstance(it, dict) and one(it.get("label")):
            out["links"].append({"label": one(it.get("label"), 40), "url": one(it.get("url"), 300)})
    plate = raw.get("avatar_plate", base.get("avatar_plate"))
    out["avatar_plate"] = plate if plate in PLATES else PLATES[0]

    t = raw.get("theme", {}) if isinstance(raw.get("theme"), dict) else {}
    bt = base["theme"]
    th = {}
    preset = t.get("preset", bt.get("preset"))
    th["preset"] = preset if (preset in PRESETS or preset == "custom") else "custom"
    for k in ("bg", "surface", "panel", "border", "text", "accent"):
        v = t.get(k, bt.get(k))
        th[k] = str(v).lower() if isinstance(v, str) and HEX_RE.match(v) else bt[k]
    th["scanlines"] = bool(t.get("scanlines", bt.get("scanlines", True)))
    try:
        so = float(t.get("scan_opacity", bt.get("scan_opacity", 0.12)))
    except (TypeError, ValueError):
        so = 0.12
    th["scan_opacity"] = round(max(0.0, min(0.6, so)), 2)
    th["glow"] = bool(t.get("glow", bt.get("glow", True)))
    sp = t.get("speed", bt.get("speed"))
    th["speed"] = sp if sp in SPEEDS else "normal"
    out["theme"] = th

    def rows(key, limit, fields):
        v = raw.get(key, base.get(key, []))
        res = []
        for it in (v if isinstance(v, list) else [])[:limit]:
            if not isinstance(it, dict):
                continue
            row = {}
            for f, w in fields:
                row[f] = one(it.get(f, ""), w)
            res.append(row)
        return res

    out["projects"] = rows("projects", 24, [("name", 80), ("stack", 160), ("description", 500),
                                             ("github_url", 300), ("live_url", 300), ("status", 30)])
    sk = raw.get("skills", base.get("skills", []))
    out["skills"] = []
    for it in (sk if isinstance(sk, list) else [])[:30]:
        if isinstance(it, dict) and one(it.get("name")):
            try:
                lv = int(float(it.get("level", 0)))
            except (TypeError, ValueError):
                lv = 0
            out["skills"].append({"name": one(it.get("name"), 60), "level": max(0, min(100, lv))})
    out["timeline"] = rows("timeline", 30, [("date", 40), ("title", 120), ("detail", 400)])
    return out


# ----------------------------------------------------------------------------
# avatar storage (bottom of this file) + Pillow processing
# ----------------------------------------------------------------------------
def _block_span(src, start, end):
    ms = re.search(r"^" + re.escape(start) + r"[^\n]*\n", src, re.M)
    if not ms:
        raise ValueError("marker not found: " + start)
    me = re.search(r"^" + re.escape(end) + r"[^\n]*$", src[ms.end():], re.M)
    if not me:
        raise ValueError("marker not found: " + end)
    return ms.end(), ms.end() + me.start()


def load_avatar_from_file():
    try:
        src = SELF.read_text(encoding="utf-8")
        a, b = _block_span(src, AV_START, AV_END)
        data = ast.literal_eval(src[a:b].split("=", 1)[1].strip())
        if isinstance(data, dict) and isinstance(data.get("source"), str):
            return {"source": data["source"]}
    except Exception:
        pass
    return {"source": ""}


STATE = {"cfg": clean_config(PROFILE_CONFIG), "avatar": load_avatar_from_file(), "dirty_avatar": False}
_CACHE = {}


def placeholder_avatar(size=512):
    im = Image.new("RGB", (size, size), (0, 0, 0))
    d = ImageDraw.Draw(im)
    f = ImageFont.load_default()
    rnd = random.Random(1337)
    chars = "01<>/{}$#=+"
    for x in range(0, size, 14):
        y0 = rnd.randint(-60, size - 40)
        n = rnd.randint(6, 22)
        for k in range(n):
            yy = y0 + k * 12
            if 0 <= yy < size:
                g = int(35 + 150 * k / n)
                d.text((x, yy), rnd.choice(chars), fill=(0, g, int(g * 0.25)), font=f)
    cx = size // 2
    d.ellipse((cx - 175, size * 0.64, cx + 175, size * 1.3), fill=(5, 11, 7), outline=(0, 190, 50), width=2)
    d.ellipse((cx - 98, size * 0.2, cx + 98, size * 0.66), fill=(4, 9, 6), outline=(0, 255, 65), width=3)
    d.ellipse((cx - 64, size * 0.3, cx + 64, size * 0.58), fill=(0, 0, 0))
    for ex in (cx - 40, cx + 16):
        d.rectangle((ex, size * 0.4, ex + 24, size * 0.425), fill=(0, 255, 65))
    d.text((cx - 14, size * 0.49), "> _", fill=(0, 255, 65), font=f)
    return im


def source_image():
    b = STATE["avatar"].get("source", "")
    if b:
        try:
            return Image.open(io.BytesIO(base64.b64decode(b))).convert("RGB")
        except Exception:
            pass
    return placeholder_avatar(512)


def square_crop(img, size=512):
    img = ImageOps.exif_transpose(img).convert("RGB")
    return ImageOps.fit(img, (size, size), Image.LANCZOS, centering=(0.5, 0.38))


def _dark_grade(img):
    g = ImageOps.autocontrast(img, cutoff=1)
    g = ImageEnhance.Color(g).enhance(0.55)
    g = ImageEnhance.Brightness(g).enhance(0.72)
    g = ImageEnhance.Contrast(g).enhance(1.35)
    s = g.size[0]
    m = (Image.radial_gradient("L").resize((s, s), Image.BICUBIC)
         .point(lambda v: max(0, min(255, int((v - 105) * 1.7)))))
    return Image.composite(Image.new("RGB", g.size, (0, 0, 0)), g, m)


def _duotone(img, accent):
    gray = ImageOps.autocontrast(ImageOps.grayscale(img), cutoff=2)
    gray = gray.point(lambda v: int(255 * ((v / 255.0) ** 1.25)))
    im = ImageOps.colorize(gray, black="#000000", white=accent).convert("RGBA")
    s = im.size[0]
    ov = Image.new("RGBA", im.size, (0, 0, 0, 0))
    d = ImageDraw.Draw(ov)
    for y in range(0, s, 4):
        d.line([(0, y), (s, y)], fill=(0, 0, 0, 115))
    return Image.alpha_composite(im, ov).convert("RGB")


def _ascii(img, accent):
    size = img.size[0]
    cw, ch = 6, 10
    cols, rows = size // cw, size // ch
    ramp = " .:-=+*#%@"
    small = ImageOps.autocontrast(ImageOps.grayscale(img).resize((cols, rows), Image.BOX), cutoff=2)
    px = small.load()
    canvas = Image.new("RGB", (size, size), (0, 0, 0))
    d = ImageDraw.Draw(canvas)
    f = ImageFont.load_default()
    ar = _rgb(accent)
    ox, oy = (size - cols * cw) // 2, (size - rows * ch) // 2
    for r in range(rows):
        for c in range(cols):
            b = px[c, r] / 255.0
            idx = int((b ** 1.1) * (len(ramp) - 1))
            if idx <= 0:
                continue
            k = 0.3 + 0.7 * b
            d.text((ox + c * cw, oy + r * ch), ramp[idx], fill=tuple(int(v * k) for v in ar), font=f)
    return canvas


def render_plate(plate, accent, size):
    src = source_image()
    if src.size != (512, 512):
        src = square_crop(src, 512)
    if plate == "crt-monochrome-duotone":
        im = _duotone(src, accent)
    elif plate == "ascii-portrait-plate":
        im = _ascii(src, accent)
    else:
        im = _dark_grade(src)
    if size != im.size[0]:
        im = im.resize((size, size), Image.LANCZOS)
    return im


def png_bytes(im):
    buf = io.BytesIO()
    im.save(buf, "PNG", optimize=True)
    return buf.getvalue()


def avatar_b64(cfg, size=480):
    key = (cfg["avatar_plate"], cfg["theme"]["accent"], hash(STATE["avatar"].get("source", "")), size)
    if key not in _CACHE:
        if len(_CACHE) > 24:
            _CACHE.clear()
        _CACHE[key] = base64.b64encode(png_bytes(render_plate(cfg["avatar_plate"], cfg["theme"]["accent"], size))).decode()
    return _CACHE[key]


# ----------------------------------------------------------------------------
# website template (index.html)
# ----------------------------------------------------------------------------
SITE_CSS = r"""
*{box-sizing:border-box;margin:0;padding:0}
html{background:var(--bg);-webkit-text-size-adjust:100%}
@media (prefers-reduced-motion:no-preference){html{scroll-behavior:smooth}}
body{background:var(--bg);color:var(--text);font:15px/1.65 var(--mono);overflow-x:hidden;min-height:100vh;overflow-wrap:anywhere}
a{color:var(--accent);text-decoration:none}
a:hover{text-decoration:underline}
:focus-visible{outline:2px solid var(--accent);outline-offset:3px}
img{max-width:100%;display:block}
#prog{position:fixed;top:0;left:0;height:2px;width:100%;background:var(--accent);transform:scaleX(0);transform-origin:0 50%;z-index:70;will-change:transform}
body.glow #prog{box-shadow:0 0 8px var(--glow)}
#badge{position:fixed;top:10px;right:10px;z-index:60;font-size:12px;line-height:1;padding:6px 10px;border:1px solid var(--border);background:rgba(0,0,0,.85);color:var(--accent);border-radius:3px;white-space:nowrap}
.crt{position:fixed;inset:0;pointer-events:none;z-index:50;opacity:var(--scan);background:repeating-linear-gradient(to bottom,transparent 0,transparent 3px,rgb(var(--ar)) 3px,rgb(var(--ar)) 4px)}
.sec{min-height:100vh;padding:clamp(72px,12vh,120px) 18px;display:flex;flex-direction:column;justify-content:center}
.hero{min-height:100svh}
.wrap{max-width:1080px;margin:0 auto;width:100%}
.pr{color:var(--accent)}
h1,h2,h3{font-weight:700;line-height:1.2}
h1{font-size:clamp(28px,6vw,48px);color:#fff}
h2.cmd{font-size:clamp(16px,3.6vw,22px);color:var(--text);margin-bottom:22px;font-weight:600}
body.glow h1,body.glow h2.cmd .pr,body.glow .pr{text-shadow:0 0 12px var(--glow)}
.win{background:var(--panel);border:1px solid var(--border);border-radius:6px;overflow:hidden}
.win-bar{display:flex;align-items:center;gap:7px;padding:9px 12px;background:var(--surface);border-bottom:1px solid var(--border);font-size:12px;color:var(--muted)}
.win-bar i{width:10px;height:10px;border-radius:50%;border:1px solid var(--accent);display:inline-block;flex:none}
.win-bar i:first-child{background:var(--accent)}
.win-title{margin-left:6px;flex:1;min-width:0;overflow:hidden;text-overflow:ellipsis;white-space:nowrap}
.online{display:inline-flex;align-items:center;gap:6px;color:var(--accent);font-weight:700;flex:none}
.dot{width:8px;height:8px;border-radius:50%;background:var(--accent);display:inline-block;animation:pulse 1.6s ease-in-out infinite}
body.glow .dot{box-shadow:0 0 8px var(--accent)}
@keyframes pulse{0%,100%{opacity:1;transform:scale(1)}50%{opacity:.3;transform:scale(.7)}}
.win-body{padding:clamp(18px,4vw,34px)}
.hero-grid{display:grid;gap:28px;grid-template-columns:1fr;align-items:center;justify-items:center}
@media(min-width:760px){.hero-grid{grid-template-columns:auto 1fr;justify-items:start;gap:44px}}
.frame{position:relative;width:min(250px,64vw);aspect-ratio:1;padding:12px;flex:none}
.frame img{width:100%;height:100%;object-fit:cover;border:1px solid var(--border);background:#000}
.frame .c{position:absolute;width:24px;height:24px;border:0 solid var(--accent)}
.frame .c.a{top:0;left:0;border-top-width:2px;border-left-width:2px}
.frame .c.b{top:0;right:0;border-top-width:2px;border-right-width:2px}
.frame .c.c2{bottom:0;left:0;border-bottom-width:2px;border-left-width:2px}
.frame .c.d{bottom:0;right:0;border-bottom-width:2px;border-right-width:2px}
.hero-text{width:100%;min-width:0}
.boot{list-style:none;color:var(--muted);font-size:13px;margin-bottom:16px}
.boot li{opacity:0;animation:fadein .5s ease forwards;animation-delay:calc(var(--i)*.28s)}
.boot b{color:var(--accent);font-weight:400}
@keyframes fadein{to{opacity:1}}
.role{color:var(--accent);margin:6px 0 14px;font-size:clamp(14px,3.2vw,18px)}
.typing{min-height:1.7em;margin-bottom:22px}
.cur{display:inline-block;width:.6em;height:1.05em;background:var(--accent);vertical-align:-.15em;margin-left:3px;animation:blink 1s steps(1) infinite}
@keyframes blink{50%{opacity:0}}
.cta{display:flex;flex-wrap:wrap;gap:12px}
.btn{display:inline-flex;align-items:center;justify-content:center;min-height:44px;padding:10px 18px;border:1px solid var(--accent);color:var(--accent);background:transparent;font:inherit;font-size:14px;border-radius:3px;cursor:pointer;text-decoration:none}
.btn:hover{background:rgba(var(--ar),.12);text-decoration:none}
.btn.pri{background:var(--accent);color:#000;font-weight:700}
.btn.pri:hover{background:var(--accent);filter:brightness(1.12)}
body.glow .btn.pri{box-shadow:0 0 16px var(--glow)}
.bio p{margin-bottom:12px;max-width:70ch}
.spec{display:grid;grid-template-columns:minmax(88px,150px) 1fr;gap:0;border:1px solid var(--border);background:var(--panel);margin-top:22px}
.spec dt,.spec dd{padding:10px 14px;border-bottom:1px solid var(--border)}
.spec dt{color:var(--accent)}
.spec dt:last-of-type,.spec dd:last-of-type{border-bottom:0}
.grid{display:grid;gap:16px;grid-template-columns:repeat(auto-fit,minmax(min(100%,290px),1fr))}
.card{background:var(--panel);border:1px solid var(--border);border-radius:6px;padding:18px;display:flex;flex-direction:column;gap:10px}
.card:hover{border-color:var(--accent)}
.card header{display:flex;justify-content:space-between;align-items:flex-start;gap:10px}
.card h3{font-size:16px;color:#fff}
.tag{font-size:11px;padding:2px 8px;border:1px solid var(--border);border-radius:3px;color:var(--muted);white-space:nowrap;display:inline-flex;align-items:center;gap:6px}
.sdot{width:7px;height:7px;border-radius:50%;border:1px solid var(--accent);display:inline-block}
.sdot[data-s=active],.sdot[data-s=stable]{background:var(--accent)}
.sdot[data-s=archived]{border-color:var(--muted)}
.stack{display:flex;flex-wrap:wrap;gap:6px}
.stack span{font-size:12px;color:var(--accent);background:var(--surface);border:1px solid var(--border);padding:1px 8px;border-radius:3px}
.card p.d{color:var(--muted);font-size:14px;flex:1}
.links{display:flex;gap:16px;flex-wrap:wrap}
.links a{min-height:44px;display:inline-flex;align-items:center;font-size:14px}
.skills{display:grid;gap:14px;max-width:760px}
.skill{display:grid;grid-template-columns:minmax(96px,190px) auto 3.5em;gap:12px;align-items:center}
.bar{letter-spacing:1px;white-space:nowrap}
.bar .f{color:var(--accent);opacity:.1;transition:opacity .28s ease;transition-delay:calc(var(--k)*70ms)}
.bar .e{color:var(--bdim)}
.skill.in .bar .f{opacity:1}
.pct{color:var(--muted);text-align:right}
@media(max-width:480px){.skill{grid-template-columns:1fr auto 3.2em;gap:8px}.skill .sk-name{grid-column:1/-1}.skill .bar{grid-column:1/3}}
.tl{position:relative;padding-left:34px;max-width:760px}
.rail-bg{position:absolute;left:8px;top:0;bottom:0;width:2px;background:var(--border)}
.rail{position:absolute;left:8px;top:0;bottom:0;width:2px;background:var(--accent);transform:scaleY(0);transform-origin:top;will-change:transform}
body.glow .rail{box-shadow:0 0 8px var(--glow)}
.tl-item{position:relative;padding-bottom:28px}
.tl-item:last-child{padding-bottom:0}
.tl-item::before{content:"";position:absolute;left:-31px;top:6px;width:12px;height:12px;border-radius:50%;border:2px solid var(--border);background:var(--bg);transition:background .3s,border-color .3s}
.tl-item.on::before{background:var(--accent);border-color:var(--accent)}
.tl-item .hash{color:var(--accent);font-size:13px}
.tl-item h3{font-size:16px;color:#fff;margin:2px 0}
.tl-item p{color:var(--muted);font-size:14px}
.signoff{margin-top:22px;color:var(--muted)}
.toast{position:fixed;left:50%;bottom:22px;transform:translate(-50%,20px);background:var(--panel);color:var(--accent);border:1px solid var(--accent);padding:10px 16px;border-radius:4px;opacity:0;pointer-events:none;transition:opacity .25s,transform .25s;z-index:80;max-width:92vw;font-size:14px}
.toast.show{opacity:1;transform:translate(-50%,0)}
.edit-fab{position:fixed;right:12px;bottom:12px;z-index:75;min-height:44px;display:inline-flex;align-items:center;padding:0 14px;background:rgba(0,0,0,.88);border:1px dashed var(--accent);color:var(--accent);font-size:12px;border-radius:3px}
.rv{opacity:0;transform:translateY(var(--dist));transition:opacity var(--dur) ease,transform var(--dur) ease;transition-delay:calc(var(--i,0)*90ms)}
.rv.in{opacity:1;transform:none}
@media (prefers-reduced-motion:reduce){.rv{opacity:1;transform:none;transition:none}.boot li{opacity:1;animation:none}.dot,.cur{animation:none}.bar .f{opacity:1;transition:none}.rail{transition:none}}
"""

SITE_JS = r"""
(function(){
'use strict';
var RM=window.matchMedia&&matchMedia('(prefers-reduced-motion: reduce)').matches;
var bar=document.getElementById('prog'),badge=document.getElementById('badge');
var secs=[].slice.call(document.querySelectorAll('section.sec'));
var rail=document.getElementById('rail'),tl=document.getElementById('tl');
var items=[].slice.call(document.querySelectorAll('.tl-item'));
var tick=false;
function pad(n){return n<10?'0'+n:''+n}
function update(){
  tick=false;
  var de=document.documentElement,max=de.scrollHeight-window.innerHeight,y=window.pageYOffset||de.scrollTop;
  bar.style.transform='scaleX('+(max>0?Math.min(1,Math.max(0,y/max)):0)+')';
  var cur=0,line=window.innerHeight*0.45;
  for(var i=0;i<secs.length;i++){if(secs[i].getBoundingClientRect().top<=line)cur=i;}
  var txt='[ '+pad(cur+1)+'/'+pad(secs.length)+' '+(secs[cur].getAttribute('data-label')||'')+' ]';
  if(badge.textContent!==txt)badge.textContent=txt;
  if(tl&&rail){
    var r=tl.getBoundingClientRect(),mark=window.innerHeight*0.65;
    var p=Math.max(0,Math.min(1,(mark-r.top)/Math.max(1,r.height)));
    rail.style.transform='scaleY('+p+')';
    for(var j=0;j<items.length;j++){items[j].classList.toggle('on',items[j].getBoundingClientRect().top<mark);}
  }
}
function onScroll(){if(!tick){tick=true;requestAnimationFrame(update);}}
window.addEventListener('scroll',onScroll,{passive:true});
window.addEventListener('resize',onScroll,{passive:true});
update();

var rv=[].slice.call(document.querySelectorAll('.rv'));
if('IntersectionObserver' in window&&!RM){
  var io=new IntersectionObserver(function(es){es.forEach(function(e){e.target.classList.toggle('in',e.isIntersecting);});},{threshold:0.12,rootMargin:'0px 0px -6% 0px'});
  rv.forEach(function(n){io.observe(n);});
}else{rv.forEach(function(n){n.classList.add('in');});}

var td=document.getElementById('typed'),lines=[];
if(td){try{lines=JSON.parse(td.getAttribute('data-lines')||'[]');}catch(e){}}
if(td&&lines.length){
  if(RM){td.textContent=lines[0];}
  else{
    var li=0,ci=0,del=false;
    (function step(){
      var s=lines[li];
      if(!del){ci++;td.textContent=s.slice(0,ci);if(ci>=s.length){del=true;return setTimeout(step,1800);}return setTimeout(step,55);}
      ci--;td.textContent=s.slice(0,ci);
      if(ci<=0){del=false;li=(li+1)%lines.length;return setTimeout(step,350);}
      setTimeout(step,28);
    })();
  }
}

[].forEach.call(document.querySelectorAll('[data-scroll]'),function(a){
  a.addEventListener('click',function(ev){
    var t=document.querySelector(a.getAttribute('href'));
    if(t){ev.preventDefault();t.scrollIntoView({behavior:RM?'auto':'smooth',block:'start'});}
  });
});

var cb=document.getElementById('copy-email'),toast=document.getElementById('toast');
function say(m){toast.textContent=m;toast.classList.add('show');clearTimeout(say.t);say.t=setTimeout(function(){toast.classList.remove('show');},2200);}
if(cb){cb.addEventListener('click',function(){
  var e=cb.getAttribute('data-email');
  function fb(){var t=document.createElement('textarea');t.value=e;t.setAttribute('readonly','');t.style.position='fixed';t.style.opacity='0';document.body.appendChild(t);t.select();try{document.execCommand('copy');say('copied: '+e);}catch(x){say('copy failed: '+e);}document.body.removeChild(t);}
  if(navigator.clipboard&&window.isSecureContext){navigator.clipboard.writeText(e).then(function(){say('copied: '+e);},fb);}else{fb();}
});}
})();
"""


def build_site(cfg, local=False):
    t = cfg["theme"]
    user, name, role = cfg["username"], cfg["name"], cfg["role"]
    gh = safe_url(cfg["github_url"]) or "https://github.com/" + user
    pages = safe_url(cfg["pages_url"]) or "https://%s.github.io" % user
    av = "data:image/png;base64," + avatar_b64(cfg, 480)
    ar = ",".join(str(v) for v in _rgb(t["accent"]))
    dist, dur = {"subtle": ("10px", "0.9s"), "normal": ("22px", "0.7s"), "snappy": ("30px", "0.4s")}[t["speed"]]
    root = (":root{--bg:%s;--surface:%s;--panel:%s;--border:%s;--text:%s;--muted:%s;--bdim:%s;--accent:%s;"
            "--ar:%s;--glow:rgba(%s,.45);--scan:%s;--dist:%s;--dur:%s;--mono:%s;color-scheme:dark}") % (
        t["bg"], t["surface"], t["panel"], t["border"], t["text"], mix(t["text"], t["bg"], 0.35),
        mix(t["text"], t["bg"], 0.72), t["accent"], ar, ar, t["scan_opacity"], dist, dur, MONO)

    # hero
    boot = ["init profile.sh", "[ ok ] loading profile: " + name, "[ ok ] role: " + role,
            "[ ok ] network: connected"]
    boot_html = "".join('<li style="--i:%d"><b>%s</b> %s</li>' % (i, "&gt;" if i == 0 else "&nbsp;", esc(b))
                        for i, b in enumerate(boot))
    hero = f"""
<section class="sec hero" id="s1" data-label="init">
 <div class="wrap">
  <div class="win rv">
   <div class="win-bar"><i></i><i></i><i></i><span class="win-title">root@github:~/{esc(user)} &mdash; bash</span><span class="online"><b class="dot"></b>ONLINE</span></div>
   <div class="win-body hero-grid">
    <div class="frame"><span class="c a"></span><span class="c b"></span><span class="c c2"></span><span class="c d"></span>
     <img src="{av}" width="480" height="480" alt="Profile portrait of {esc(name)}"></div>
    <div class="hero-text">
     <ul class="boot" aria-label="boot log">{boot_html}</ul>
     <h1>{esc(name)}</h1>
     <p class="role">{esc(role)}</p>
     <p class="typing"><span class="pr">$</span> <span id="typed" data-lines="{esc(json.dumps(cfg['typing_lines']))}"></span><span class="cur" aria-hidden="true"></span></p>
     <div class="cta"><a class="btn pri" href="{esc(gh)}" rel="noopener">github.com/{esc(user)}</a>
      <a class="btn" href="#s2" data-scroll aria-label="Scroll down to the next section">&darr; scroll</a></div>
    </div>
   </div>
  </div>
 </div>
</section>"""

    # identity
    spec = [("name", name), ("user", "@" + user), ("role", role), ("location", cfg["location"]),
            ("timezone", cfg["timezone"]), ("email", cfg["email"]), ("github", gh), ("site", pages)]
    spec_html = "".join("<dt>%s</dt><dd>%s</dd>" % (esc(k), esc(v)) for k, v in spec if v)
    bio_html = "".join('<p class="rv" style="--i:%d">%s</p>' % (i, esc(b)) for i, b in enumerate(cfg["bio"]))
    ident = f"""
<section class="sec" id="s2" data-label="whoami">
 <div class="wrap">
  <h2 class="cmd rv"><span class="pr">$</span> whoami &amp;&amp; cat /etc/profile</h2>
  <div class="bio">{bio_html}</div>
  <dl class="spec rv" style="--i:{len(cfg['bio'])}">{spec_html}</dl>
 </div>
</section>"""

    # projects
    cards = []
    for i, p in enumerate(cfg["projects"]):
        stack = "".join("<span>%s</span>" % esc(s.strip()) for s in p["stack"].split(",") if s.strip())
        links = ""
        if safe_url(p["github_url"]):
            links += '<a href="%s" rel="noopener">[ repo ]</a>' % esc(safe_url(p["github_url"]))
        if safe_url(p["live_url"]):
            links += '<a href="%s" rel="noopener">[ live ]</a>' % esc(safe_url(p["live_url"]))
        st = p["status"].lower()
        stag = '<span class="tag"><b class="sdot" data-s="%s"></b>%s</span>' % (esc(re.sub(r"[^a-z0-9-]", "", st)), esc(st)) if st else ""
        cards.append(f'<article class="card rv" style="--i:{i % 6}"><header><h3>{esc(p["name"])}</h3>{stag}</header>'
                     f'<div class="stack">{stack}</div><p class="d">{esc(p["description"])}</p><div class="links">{links}</div></article>')
    projs = f"""
<section class="sec" id="s3" data-label="repos">
 <div class="wrap">
  <h2 class="cmd rv"><span class="pr">$</span> ls -la ./repos</h2>
  <div class="grid">{''.join(cards)}</div>
 </div>
</section>"""

    # skills
    sk = []
    for i, s in enumerate(cfg["skills"]):
        filled = round(s["level"] / 10.0)
        segs = "".join('<span class="f" style="--k:%d">&#9608;</span>' % k for k in range(filled)) + \
               "".join('<span class="e">&#9617;</span>' for _ in range(10 - filled))
        sk.append(f'<div class="skill rv" style="--i:{i % 6}"><span class="sk-name">{esc(s["name"])}</span>'
                  f'<span class="bar" role="img" aria-label="{esc(s["name"])}: {s["level"]} percent">[{segs}]</span>'
                  f'<span class="pct">{s["level"]}%</span></div>')
    skills = f"""
<section class="sec" id="s4" data-label="stack">
 <div class="wrap">
  <h2 class="cmd rv"><span class="pr">$</span> cat stack.conf</h2>
  <div class="skills">{''.join(sk)}</div>
 </div>
</section>"""

    # timeline
    tli = "".join(f'<div class="tl-item rv"><span class="hash">* {esc(e["date"])}</span><h3>{esc(e["title"])}</h3><p>{esc(e["detail"])}</p></div>'
                  for e in cfg["timeline"])
    tline = f"""
<section class="sec" id="s5" data-label="log">
 <div class="wrap">
  <h2 class="cmd rv"><span class="pr">$</span> git log --graph --oneline</h2>
  <div class="tl" id="tl"><div class="rail-bg"></div><div class="rail" id="rail"></div>{tli}</div>
 </div>
</section>"""

    # footer
    acts = ""
    if cfg["email"]:
        acts += '<button type="button" class="btn pri" id="copy-email" data-email="%s">[ copy email ]</button>' % esc(cfg["email"])
        acts += '<a class="btn" href="mailto:%s">[ send mail ]</a>' % esc(cfg["email"])
    for l in cfg["links"]:
        if safe_url(l["url"]):
            acts += '<a class="btn" href="%s" rel="noopener">[ %s ]</a>' % (esc(safe_url(l["url"])), esc(l["label"]))
    foot = f"""
<section class="sec" id="s6" data-label="ssh">
 <div class="wrap">
  <h2 class="cmd rv"><span class="pr">$</span> ssh connect@{esc(user)}</h2>
  <div class="win rv"><div class="win-bar"><i></i><i></i><i></i><span class="win-title">connect@{esc(user)} &mdash; ssh</span></div>
   <div class="win-body"><p style="margin-bottom:18px">Connection established. Choose a channel:</p>
    <div class="cta">{acts}</div>
    <p class="signoff"><span class="pr">$</span> logout<br>Connection to {esc(user)} closed.<span class="cur" aria-hidden="true"></span></p>
   </div></div>
 </div>
</section>"""

    crt = '<div class="crt" aria-hidden="true"></div>' if t["scanlines"] else ""
    fab = '<a class="edit-fab" href="/edit">[ EDIT / THEME ]</a>' if local else ""
    desc = esc(trunc(" ".join(cfg["bio"]) or role, 150))
    return f"""<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="dark">
<meta name="description" content="{desc}">
<title>{esc(name)} &mdash; {esc(role)}</title>
<link rel="icon" href="data:,">
<style>{root}{SITE_CSS}</style>
<noscript><style>.rv{{opacity:1;transform:none}}.bar .f{{opacity:1}}</style></noscript>
</head>
<body class="{'glow' if t['glow'] else ''}">
<div id="prog" aria-hidden="true"></div>
<div id="badge" aria-hidden="true">[ 01/06 init ]</div>
{crt}
<main>{hero}{ident}{projs}{skills}{tline}{foot}</main>
<div id="toast" class="toast" role="status" aria-live="polite"></div>
{fab}
<script>{SITE_JS}</script>
</body>
</html>
"""


# ----------------------------------------------------------------------------
# SVG assets
# ----------------------------------------------------------------------------
def build_hero_svg(cfg):
    t = cfg["theme"]
    A, TXT, PAN, SUR, BRD = t["accent"], t["text"], t["panel"], t["surface"], t["border"]
    MUT = mix(t["text"], "#000000", 0.35)
    user = cfg["username"]
    av = avatar_b64(cfg, 256)
    cw, fs, tx = 10.2, 17, 290
    lines = [
        ("$ init profile.sh", A),
        ("> user    : " + trunc(cfg["name"], 36), TXT),
        ("> handle  : @" + trunc(user, 34), TXT),
        ("> role    : " + trunc(cfg["role"], 36), TXT),
        ("> status  : " + trunc(cfg["typing_lines"][0], 34), MUT if False else TXT),
        ("$ ", A),
    ]
    clips, texts, tcur = [], [], 0.4
    y = 112
    for i, (s, col) in enumerate(lines):
        n = len(s)
        dur = max(0.2, n * 0.04)
        vals = ";".join(str(round(k * cw, 1)) for k in range(n + 2))
        clips.append(
            f'<clipPath id="c{i}"><rect x="{tx - 2}" y="{y - 22}" width="0" height="32">'
            f'<animate attributeName="width" calcMode="discrete" values="{vals}" dur="{dur:.2f}s" begin="{tcur:.2f}s" fill="freeze"/></rect></clipPath>')
        texts.append(f'<text x="{tx}" y="{y}" class="t" fill="{col}" clip-path="url(#c{i})" xml:space="preserve">{esc(s)}</text>')
        last_end, last_x, last_y = tcur + dur, tx + n * cw, y
        tcur += dur + 0.3
        y += 38
    cur = (f'<g class="blink"><rect x="{last_x:.1f}" y="{last_y - 16}" width="10" height="20" fill="{A}" opacity="0">'
           f'<animate attributeName="opacity" values="0;1" dur="0.01s" begin="{last_end:.2f}s" fill="freeze"/></rect></g>')
    ax, ay, asz = 40, 70, 216
    br = lambda d: f'<path d="{d}" fill="none" stroke="{A}" stroke-width="3"/>'
    brackets = (br(f"M{ax-12},{ay+22} V{ay-12} H{ax+22}") + br(f"M{ax+asz-22},{ay-12} H{ax+asz+12} V{ay+22}") +
                br(f"M{ax-12},{ay+asz-22} V{ay+asz+12} H{ax+22}") + br(f"M{ax+asz-22},{ay+asz+12} H{ax+asz+12} V{ay+asz-22}"))
    W, H = 900, 380
    return f"""<svg xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" width="{W}" height="{H}" viewBox="0 0 {W} {H}" role="img" aria-label="{esc(cfg['name'])} terminal profile card">
<title>{esc(cfg['name'])} - @{esc(user)}</title>
<style><![CDATA[
.t{{font-family:{MONO};font-size:{fs}px;white-space:pre}}
.h{{font-family:{MONO};font-size:13px}}
.beam{{animation:scan 4.5s linear infinite}}
.blink{{animation:blink 1s steps(1) infinite}}
@keyframes scan{{from{{transform:translateY(0)}}to{{transform:translateY(250px)}}}}
@keyframes blink{{50%{{opacity:0}}}}
@media (prefers-reduced-motion:reduce){{.beam,.blink{{animation:none}}}}
]]></style>
<defs>
<linearGradient id="beam" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="{A}" stop-opacity="0"/><stop offset="0.6" stop-color="{A}" stop-opacity="0.16"/><stop offset="1" stop-color="{A}" stop-opacity="0"/></linearGradient>
<pattern id="sl" width="4" height="4" patternUnits="userSpaceOnUse"><rect width="4" height="1" fill="{A}" opacity="0.07"/></pattern>
<clipPath id="body"><rect x="1" y="38" width="{W-2}" height="{H-39}"/></clipPath>
{''.join(clips)}
</defs>
<rect x="0.5" y="0.5" width="{W-1}" height="{H-1}" rx="6" fill="#000000" stroke="{BRD}"/>
<rect x="1" y="1" width="{W-2}" height="36" rx="5" fill="{SUR}"/>
<line x1="1" y1="37" x2="{W-1}" y2="37" stroke="{BRD}"/>
<circle cx="22" cy="19" r="5.5" fill="{A}"/><circle cx="42" cy="19" r="5.5" fill="none" stroke="{A}"/><circle cx="62" cy="19" r="5.5" fill="none" stroke="{A}"/>
<text x="86" y="23" class="h" fill="{MUT}">root@github:~/{esc(user)} \u2014 bash</text>
<circle cx="{W-92}" cy="19" r="4" fill="{A}"><animate attributeName="opacity" values="1;0.2;1" dur="1.6s" repeatCount="indefinite"/><animate attributeName="r" values="4;2.6;4" dur="1.6s" repeatCount="indefinite"/></circle>
<text x="{W-80}" y="23" class="h" fill="{A}" font-weight="700">ONLINE</text>
<image x="{ax}" y="{ay}" width="{asz}" height="{asz}" preserveAspectRatio="xMidYMid slice" href="data:image/png;base64,{av}" xlink:href="data:image/png;base64,{av}"/>
{brackets}
<text x="{ax}" y="{ay+asz+40}" class="h" fill="{A}">[ @{esc(trunc(user, 24))} ]</text>
{''.join(texts)}
{cur}
<g clip-path="url(#body)"><rect class="beam" x="1" y="30" width="{W-2}" height="90" fill="url(#beam)"/><rect x="1" y="38" width="{W-2}" height="{H-39}" fill="url(#sl)"/></g>
<line x1="1" y1="{H-34}" x2="{W-1}" y2="{H-34}" stroke="{BRD}"/>
<text x="20" y="{H-13}" class="h" fill="{MUT}">github.com/{esc(user)}</text>
<text x="{W-20}" y="{H-13}" class="h" fill="{MUT}" text-anchor="end">{esc(trunc(cfg['location'], 40))}</text>
</svg>
"""


def build_divider_svg(cfg):
    t = cfg["theme"]
    A, BRD = t["accent"], t["border"]
    return f"""<svg xmlns="http://www.w3.org/2000/svg" width="900" height="20" viewBox="0 0 900 20" role="img" aria-label="scanline divider">
<defs>
<linearGradient id="p" x1="0" y1="0" x2="1" y2="0"><stop offset="0" stop-color="{A}" stop-opacity="0"/><stop offset="0.5" stop-color="{A}"/><stop offset="1" stop-color="{A}" stop-opacity="0"/></linearGradient>
<pattern id="k" width="30" height="20" patternUnits="userSpaceOnUse"><rect x="0" y="6" width="1" height="8" fill="{BRD}"/></pattern>
</defs>
<rect width="900" height="20" fill="#000000"/>
<rect width="900" height="20" fill="url(#k)"/>
<rect y="9.5" width="900" height="1" fill="{BRD}"/>
<rect y="8" width="240" height="4" fill="url(#p)"><animate attributeName="x" from="-240" to="900" dur="3.2s" repeatCount="indefinite"/></rect>
<rect y="9" width="900" height="2" fill="{A}" opacity="0.08"><animate attributeName="opacity" values="0.04;0.14;0.04" dur="2.4s" repeatCount="indefinite"/></rect>
</svg>
"""


# ----------------------------------------------------------------------------
# README.md
# ----------------------------------------------------------------------------
def build_readme(cfg):
    u = cfg["username"]
    gh = safe_url(cfg["github_url"]) or "https://github.com/" + u
    pages = safe_url(cfg["pages_url"]) or "https://%s.github.io" % u
    L = ['<div align="center">',
         '  <img src="./assets/hero-terminal.svg" alt="%s terminal profile card" width="100%%">' % esc(cfg["name"]),
         '</div>', '',
         '<p align="center">',
         '  <a href="%s"><kbd>&nbsp;&#9654;&nbsp;OPEN&nbsp;LIVE&nbsp;SCROLL&nbsp;SITE&nbsp;</kbd></a>' % esc(pages),
         '</p>', '',
         '<div align="center"><img src="./assets/scanline-divider.svg" alt="" width="100%"></div>', '',
         '## `$ whoami`', '']
    for b in cfg["bio"]:
        L += [md(b), '']
    L += ['```ini', '[profile]', 'name     = ' + one(cfg["name"]), 'user     = @' + u, 'role     = ' + one(cfg["role"])]
    for k in ("location", "timezone", "email"):
        if cfg[k]:
            L.append("%-8s = %s" % (k, cfg[k]))
    L += ['site     = ' + pages, '```', '']
    if cfg["projects"]:
        L += ['## `$ ls -la ./repos`', '', '| Repo | Stack | Status | Links |', '| --- | --- | --- | --- |']
        for p in cfg["projects"]:
            nm = p["name"].replace("`", "")
            g = safe_url(p["github_url"])
            name_md = "[`%s`](%s)" % (nm, g) if g else "`%s`" % nm
            lk = []
            if g:
                lk.append("[repo](%s)" % g)
            if safe_url(p["live_url"]):
                lk.append("[live](%s)" % safe_url(p["live_url"]))
            L.append("| %s | %s | <code>%s</code> | %s |" % (name_md, md(p["stack"]), md(p["status"]), " &middot; ".join(lk)))
        L.append("")
    if cfg["skills"]:
        w = max(len(s["name"]) for s in cfg["skills"])
        L += ['## `$ cat stack.conf`', '', '```ini']
        for s in cfg["skills"]:
            f = round(s["level"] / 10.0)
            L.append("%s [%s%s] %3d%%" % (s["name"].ljust(w), "\u2588" * f, "\u2591" * (10 - f), s["level"]))
        L += ['```', '']
    if cfg["timeline"]:
        L += ['## `$ git log --graph --oneline`', '']
        for e in cfg["timeline"]:
            L.append("- `%s` **%s** &mdash; %s" % (e["date"].replace("`", ""), md(e["title"]), md(e["detail"])))
        L.append("")
    L += ['## `$ ssh connect@%s`' % u, '']
    ct = ["[GitHub](%s)" % gh]
    if cfg["email"]:
        ct.append("[Email](mailto:%s)" % cfg["email"])
    for l in cfg["links"]:
        if safe_url(l["url"]) and l["label"].lower() != "github":
            ct.append("[%s](%s)" % (md(l["label"]), safe_url(l["url"])))
    L += [" &middot; ".join(ct), '',
          '<div align="center"><img src="./assets/scanline-divider.svg" alt="" width="100%"></div>', '',
          '<p align="center"><sub><code>connection to %s closed.</code></sub></p>' % esc(u), '']
    return "\n".join(L)


# ----------------------------------------------------------------------------
# exports + source writing
# ----------------------------------------------------------------------------
def export_files(cfg):
    return {
        "index.html": build_site(cfg).encode("utf-8"),
        "README.md": build_readme(cfg).encode("utf-8"),
        "hero-terminal.svg": build_hero_svg(cfg).encode("utf-8"),
        "scanline-divider.svg": build_divider_svg(cfg).encode("utf-8"),
    }


def export_zip(cfg):
    f = export_files(cfg)
    buf = io.BytesIO()
    with zipfile.ZipFile(buf, "w", zipfile.ZIP_DEFLATED) as z:
        z.writestr("index.html", f["index.html"])
        z.writestr("README.md", f["README.md"])
        z.writestr("assets/hero-terminal.svg", f["hero-terminal.svg"])
        z.writestr("assets/scanline-divider.svg", f["scanline-divider.svg"])
    return buf.getvalue()


def _replace_block(src, start, end, content):
    a, b = _block_span(src, start, end)
    return src[:a] + content.rstrip("\n") + "\n" + src[b:]


def build_source(cfg, avatar):
    src = SELF.read_text(encoding="utf-8")
    cfg_lit = pprint.pformat(cfg, width=96, sort_dicts=False)
    av_lit = repr({"source": avatar.get("source", "")})
    ast.literal_eval(cfg_lit)
    ast.literal_eval(av_lit)
    src = _replace_block(src, CFG_START, CFG_END, "PROFILE_CONFIG = " + cfg_lit)
    src = _replace_block(src, AV_START, AV_END, "AVATAR_DATA = " + av_lit)
    a, b = _block_span(src, CFG_START, CFG_END)
    ast.literal_eval(src[a:b].split("=", 1)[1].strip())
    a, b = _block_span(src, AV_START, AV_END)
    ast.literal_eval(src[a:b].split("=", 1)[1].strip())
    compile(src, str(SELF), "exec")
    return src


def save_source(cfg, avatar):
    src = build_source(cfg, avatar)
    tmp = SELF.with_name(SELF.name + ".tmp%d" % os.getpid())
    try:
        tmp.write_bytes(src.encode("utf-8"))
        os.replace(str(tmp), str(SELF))
    finally:
        if tmp.exists():
            try:
                tmp.unlink()
            except OSError:
                pass


# ----------------------------------------------------------------------------
# /edit page
# ----------------------------------------------------------------------------
EDIT_HTML = r"""<!DOCTYPE html>
<html lang="en"><head><meta charset="utf-8"><meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="color-scheme" content="dark"><title>EDIT / THEME - github_hacker_profile</title><link rel="icon" href="data:,">
<style>
:root{--bg:#000;--panel:#080d09;--surface:#040705;--border:#17331d;--text:#c9d1d9;--muted:#8b949e;--accent:#00ff41;--mono:__MONO__;color-scheme:dark}
*{box-sizing:border-box;margin:0;padding:0}
body{background:#000;color:var(--text);font:14px/1.6 var(--mono);padding:0 14px 90px;overflow-wrap:anywhere}
a{color:var(--accent)}
:focus-visible{outline:2px solid var(--accent);outline-offset:2px}
header.top{max-width:1100px;margin:0 auto;padding:22px 0 8px;display:flex;flex-wrap:wrap;gap:12px;align-items:center;justify-content:space-between}
h1{font-size:20px;color:#fff}h1 span{color:var(--accent)}
main{max-width:1100px;margin:0 auto;display:grid;gap:18px}
.win{background:var(--panel);border:1px solid var(--border);border-radius:6px}
.win>h2{font-size:14px;padding:10px 14px;background:var(--surface);border-bottom:1px solid var(--border);color:var(--accent);font-weight:600}
.body{padding:14px;display:grid;gap:14px}
.cols{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(min(100%,250px),1fr))}
label.fld{display:grid;gap:4px}
label.fld>span{font-size:12px;color:var(--muted)}
input[type=text],input[type=email],select,textarea{width:100%;min-height:44px;background:#000;color:var(--text);border:1px solid var(--border);border-radius:3px;padding:9px 10px;font:inherit}
textarea{min-height:88px;resize:vertical}
input[type=color]{width:56px;min-height:44px;background:#000;border:1px solid var(--border);padding:2px;border-radius:3px}
input[type=range]{width:100%;min-height:44px;accent-color:var(--accent)}
.hexrow{display:flex;gap:8px}
.btn{min-height:44px;padding:8px 14px;border:1px solid var(--accent);background:transparent;color:var(--accent);font:inherit;border-radius:3px;cursor:pointer}
.btn:hover{background:rgba(0,255,65,.1)}
.btn.pri{background:var(--accent);color:#000;font-weight:700}
.btn.sm{min-width:44px;padding:6px 10px}
.btn.danger{border-color:#ff3b30;color:#ff6b62}
.row{border:1px solid var(--border);border-radius:4px;padding:12px;display:grid;gap:10px;background:#000}
.row .ctl{display:flex;gap:8px;flex-wrap:wrap;justify-content:flex-end}
.plates{display:grid;gap:12px;grid-template-columns:repeat(auto-fit,minmax(min(100%,180px),1fr))}
.plate{border:1px solid var(--border);background:#000;color:var(--text);padding:8px;cursor:pointer;font:inherit;border-radius:4px;display:grid;gap:6px;text-align:left}
.plate img{width:100%;aspect-ratio:1;object-fit:cover;background:#000}
.plate[aria-pressed=true]{border-color:var(--accent);box-shadow:0 0 0 1px var(--accent)}
.presets{display:flex;gap:10px;flex-wrap:wrap}
.pre{display:inline-flex;align-items:center;gap:8px}
.pre i{width:14px;height:14px;display:inline-block;border-radius:2px}
.pre[aria-pressed=true]{background:rgba(255,255,255,.08);border-width:2px}
.chk{display:flex;align-items:center;gap:10px;min-height:44px}
.chk input{width:22px;height:22px;accent-color:var(--accent)}
.note{border:1px dashed var(--border);padding:10px 12px;color:var(--muted);font-size:13px;border-radius:4px}
.exp{display:flex;gap:10px;flex-wrap:wrap}
#readme{min-height:260px;font-size:12px;white-space:pre}
output{color:var(--accent)}
.bar{position:fixed;left:0;right:0;bottom:0;background:rgba(0,0,0,.94);border-top:1px solid var(--border);padding:10px 14px;display:flex;gap:10px;flex-wrap:wrap;align-items:center;justify-content:center;z-index:5}
#status{font-size:13px;color:var(--muted)}
</style></head>
<body>
<header class="top"><h1><span>$</span> ./edit --theme</h1><div class="exp"><button class="btn" data-open="/">[ open live preview ]</button></div></header>
<main>
<section class="win"><h2>$ photo --process</h2><div class="body">
 <label class="fld"><span>Upload profile photo (JPG / PNG / WebP) - cropped to a square and processed into 3 dark plates</span>
 <input type="file" id="photo" accept="image/png,image/jpeg,image/webp"></label>
 <div class="plates" id="plates"></div>
 <div class="exp"><button class="btn" id="resetPhoto">[ use default terminal avatar ]</button></div>
 <p class="note">The round picture at the top-left of your GitHub account is separate. Change it at <b>GitHub &rarr; Settings &rarr; Public profile &rarr; Profile picture</b>. The photo here is used inside your website and inside hero-terminal.svg.</p>
</div></section>

<section class="win"><h2>$ whoami --edit</h2><div class="body"><div class="cols">
 <label class="fld"><span>Display name</span><input type="text" data-k="name"></label>
 <label class="fld"><span>GitHub username</span><input type="text" data-k="username"></label>
 <label class="fld"><span>Role / title</span><input type="text" data-k="role"></label>
 <label class="fld"><span>City</span><input type="text" data-k="location"></label>
 <label class="fld"><span>Timezone</span><input type="text" data-k="timezone"></label>
 <label class="fld"><span>Email</span><input type="email" data-k="email"></label>
 <label class="fld"><span>GitHub profile URL (blank = auto)</span><input type="text" data-k="github_url"></label>
 <label class="fld"><span>GitHub Pages URL (blank = https://USERNAME.github.io)</span><input type="text" data-k="pages_url"></label>
</div>
 <label class="fld"><span>Rotating typing lines (one per line)</span><textarea data-k="typing_lines" data-t="lines"></textarea></label>
 <label class="fld"><span>Bio lines (one per line)</span><textarea data-k="bio" data-t="lines"></textarea></label>
 <label class="fld"><span>Social / repo links (one per line: Label | https://url)</span><textarea data-k="links" data-t="links"></textarea></label>
</div></section>

<section class="win"><h2>$ theme --set</h2><div class="body">
 <div class="presets" id="presets" role="group" aria-label="Accent presets"></div>
 <div class="cols" id="colors"></div>
 <div class="cols">
  <label class="chk"><input type="checkbox" data-k="theme.scanlines"><span>CRT scanline overlay</span></label>
  <label class="chk"><input type="checkbox" data-k="theme.glow"><span>Neon glow</span></label>
  <label class="fld"><span>Scanline opacity <output id="soOut"></output></span><input type="range" min="0" max="0.6" step="0.01" data-k="theme.scan_opacity"></label>
  <label class="fld"><span>Scroll animation speed</span><select data-k="theme.speed"><option>subtle</option><option>normal</option><option>snappy</option></select></label>
 </div>
</div></section>

<section class="win"><h2>$ ls ./repos --edit</h2><div class="body"><div id="list-projects" class="body" style="padding:0"></div><div><button class="btn" data-add="projects">[ + add project ]</button></div></div></section>
<section class="win"><h2>$ cat stack.conf --edit</h2><div class="body"><div id="list-skills" class="body" style="padding:0"></div><div><button class="btn" data-add="skills">[ + add skill ]</button></div></div></section>
<section class="win"><h2>$ git log --edit</h2><div class="body"><div id="list-timeline" class="body" style="padding:0"></div><div><button class="btn" data-add="timeline">[ + add entry ]</button></div></div></section>

<section class="win"><h2>$ export --all</h2><div class="body">
 <div class="exp">
  <button class="btn pri" data-dl="/export/pack.zip">Download GitHub Export Pack (.zip)</button>
  <button class="btn" data-dl="/export/index.html">Download index.html</button>
  <button class="btn" data-dl="/export/README.md">Download README.md</button>
  <button class="btn" data-dl="/export/hero-terminal.svg">Download hero-terminal.svg</button>
  <button class="btn" data-dl="/export/scanline-divider.svg">Download scanline-divider.svg</button>
 </div>
 <label class="fld"><span>Generated README.md (copy &amp; paste into USERNAME/USERNAME)</span><textarea id="readme" readonly></textarea></label>
 <div class="exp"><button class="btn" id="copyReadme">[ copy README.md ]</button></div>
</div></section>
</main>
<div class="bar"><button class="btn pri" id="save">Save to __SELF__</button><a class="btn" id="fallback" href="/export/source.py" style="display:none;text-decoration:none;display:none;align-items:center">Download updated .py</a><span id="status" role="status" aria-live="polite"></span></div>
<datalist id="statuses"><option value="active"><option value="stable"><option value="wip"><option value="experimental"><option value="archived"></datalist>
<script id="cfgdata" type="application/json">__CFG__</script>
<script id="presetdata" type="application/json">__PRESETS__</script>
<script>
(function(){
'use strict';
var $=function(s){return document.querySelector(s)};
var cfg=JSON.parse($('#cfgdata').textContent),PRE=JSON.parse($('#presetdata').textContent);
var PLATES=['original-dark-grade','crt-monochrome-duotone','ascii-portrait-plate'];
var timer=null;
function el(t,c,x){var e=document.createElement(t);if(c)e.className=c;if(x!==undefined)e.textContent=x;return e}
function hex2(n){n=Math.max(0,Math.min(255,Math.round(n)));return (n<16?'0':'')+n.toString(16)}
function mix(a,b,t){var o='#';for(var i=1;i<7;i+=2){var x=parseInt(a.substr(i,2),16),y=parseInt(b.substr(i,2),16);o+=hex2(x*(1-t)+y*t)}return o}
function getP(k){return k.split('.').reduce(function(o,p){return o[p]},cfg)}
function setP(k,v){var p=k.split('.'),l=p.pop(),o=p.reduce(function(o,q){return o[q]},cfg);o[l]=v}
function setStatus(m){$('#status').textContent=m}
function applyAccent(){document.documentElement.style.setProperty('--accent',cfg.theme.accent)}
async function push(){clearTimeout(timer);try{await fetch('/api/config',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(cfg)});refreshPlates();refreshReadme()}catch(e){setStatus('server not reachable')}}
function sched(){clearTimeout(timer);timer=setTimeout(push,450);applyAccent()}

function toDisp(k,t){var v=getP(k);if(t==='lines')return v.join('\n');if(t==='links')return v.map(function(l){return l.label+' | '+l.url}).join('\n');return v}
function fromDisp(v,t){if(t==='lines')return v.split('\n').map(function(s){return s.trim()}).filter(Boolean);
 if(t==='links')return v.split('\n').map(function(s){var i=s.indexOf('|');return i<0?{label:s.trim(),url:''}:{label:s.slice(0,i).trim(),url:s.slice(i+1).trim()}}).filter(function(o){return o.label});return v}
function syncAll(except){document.querySelectorAll('[data-k]').forEach(function(i){if(i===except)return;var v=toDisp(i.getAttribute('data-k'),i.getAttribute('data-t'));
 if(i.type==='checkbox')i.checked=!!v;else i.value=v});$('#soOut').textContent=cfg.theme.scan_opacity;markPresets()}
document.addEventListener('input',function(e){var i=e.target,k=i.getAttribute&&i.getAttribute('data-k');if(!k)return;
 var t=i.getAttribute('data-t'),v;
 if(i.type==='checkbox')v=i.checked;else if(i.type==='range')v=parseFloat(i.value);else v=fromDisp(i.value,t);
 if(i.getAttribute('data-hex')!==null&&!/^#[0-9a-fA-F]{6}$/.test(i.value))return;
 setP(k,v);if(k.indexOf('theme.')===0&&/theme\.(bg|surface|panel|border|text|accent)$/.test(k)){cfg.theme.preset='custom'}
 syncAll(i);sched()});
document.addEventListener('change',function(e){var i=e.target;if(i.getAttribute&&i.getAttribute('data-k')&&i.tagName==='SELECT'){setP(i.getAttribute('data-k'),i.value);sched()}});

var COLS=[['bg','Background'],['surface','Surface'],['panel','Terminal panel'],['border','Border'],['text','Text'],['accent','Accent']];
COLS.forEach(function(c){var w=el('div','fld');w.style.display='grid';w.style.gap='4px';w.appendChild(el('span','',c[1]+' colour')).style.cssText='font-size:12px;color:#8b949e';
 var r=el('div','hexrow'),a=el('input');a.type='color';a.setAttribute('data-k','theme.'+c[0]);a.setAttribute('aria-label',c[1]+' colour picker');
 var b=el('input');b.type='text';b.setAttribute('data-k','theme.'+c[0]);b.setAttribute('data-hex','');b.setAttribute('aria-label',c[1]+' hex value');b.maxLength=7;
 r.appendChild(a);r.appendChild(b);w.appendChild(r);$('#colors').appendChild(w)});
Object.keys(PRE).forEach(function(n){var b=el('button','btn pre');b.type='button';b.setAttribute('data-p',n);b.setAttribute('aria-pressed','false');
 var s=el('i');s.style.background=PRE[n];b.appendChild(s);b.appendChild(document.createTextNode(n));
 b.addEventListener('click',function(){cfg.theme.preset=n;cfg.theme.accent=PRE[n];cfg.theme.border=mix(PRE[n],cfg.theme.bg,0.78);syncAll();sched()});$('#presets').appendChild(b)});
function markPresets(){document.querySelectorAll('[data-p]').forEach(function(b){b.setAttribute('aria-pressed',String(cfg.theme.preset===b.getAttribute('data-p')))})}

function refreshPlates(){var box=$('#plates');if(!box.children.length){PLATES.forEach(function(p){var b=el('button','plate');b.type='button';b.setAttribute('data-plate',p);
 var im=el('img');im.alt=p+' avatar preview';b.appendChild(im);b.appendChild(el('span','',p));
 b.addEventListener('click',function(){cfg.avatar_plate=p;refreshPlates();sched()});box.appendChild(b)})}
 box.querySelectorAll('.plate').forEach(function(b){var p=b.getAttribute('data-plate');b.setAttribute('aria-pressed',String(cfg.avatar_plate===p));b.querySelector('img').src='/plate/'+p+'.png?t='+Date.now()})}
$('#photo').addEventListener('change',async function(){var f=this.files[0];if(!f)return;setStatus('processing photo...');var fd=new FormData();fd.append('photo',f);
 try{var r=await fetch('/api/avatar',{method:'POST',body:fd});var j=await r.json();setStatus(j.ok?'photo processed - remember to save':'error: '+j.error);refreshPlates();refreshReadme()}catch(e){setStatus('upload failed')}});
$('#resetPhoto').addEventListener('click',async function(){await fetch('/api/avatar/reset',{method:'POST'});setStatus('default avatar restored');refreshPlates();refreshReadme()});

var LISTS={
 projects:{f:[['name','Name','text'],['stack','Stack (comma separated)','text'],['description','Description','area'],['github_url','GitHub URL','text'],['live_url','Live URL','text'],['status','Status tag','status']],b:{name:'new-repo',stack:'Python',description:'',github_url:'',live_url:'',status:'active'}},
 skills:{f:[['name','Skill / module','text'],['level','Level','range']],b:{name:'new-skill',level:50}},
 timeline:{f:[['date','Date / tag','text'],['title','Title','text'],['detail','Detail','area']],b:{date:'2026',title:'new commit',detail:''}}};
function fieldEl(it,f){var k=f[0],type=f[2],w=el('label','fld');w.appendChild(el('span','',f[1]));var inp,out;
 if(type==='area'){inp=el('textarea');inp.rows=3}else if(type==='range'){inp=el('input');inp.type='range';inp.min=0;inp.max=100;out=el('output','',it[k]+'%')}
 else{inp=el('input');inp.type='text';if(type==='status')inp.setAttribute('list','statuses')}
 inp.value=it[k];inp.addEventListener('input',function(){it[k]=type==='range'?parseInt(inp.value,10):inp.value;if(out)out.textContent=inp.value+'%';sched()});
 w.appendChild(inp);if(out)w.appendChild(out);return w}
function renderList(key){var box=$('#list-'+key),arr=cfg[key];box.textContent='';
 arr.forEach(function(it,i){var row=el('div','row'),cols=el('div','cols');LISTS[key].f.forEach(function(f){cols.appendChild(fieldEl(it,f))});row.appendChild(cols);
  var ctl=el('div','ctl');
  function mk(t,l,fn,c){var b=el('button','btn sm '+(c||''),t);b.type='button';b.setAttribute('aria-label',l+' '+key+' item '+(i+1));b.addEventListener('click',fn);ctl.appendChild(b)}
  mk('\u2191','Move up',function(){mv(key,i,-1)});mk('\u2193','Move down',function(){mv(key,i,1)});mk('\u2715','Delete',function(){arr.splice(i,1);renderList(key);sched()},'danger');
  row.appendChild(ctl);box.appendChild(row)})}
function mv(key,i,d){var a=cfg[key],j=i+d;if(j<0||j>=a.length)return;var t=a[i];a[i]=a[j];a[j]=t;renderList(key);sched()}
document.querySelectorAll('[data-add]').forEach(function(b){b.addEventListener('click',function(){var k=b.getAttribute('data-add');cfg[k].push(JSON.parse(JSON.stringify(LISTS[k].b)));renderList(k);sched()})});

async function refreshReadme(){try{var r=await fetch('/api/readme');$('#readme').value=await r.text()}catch(e){}}
$('#copyReadme').addEventListener('click',async function(){var t=$('#readme');try{await navigator.clipboard.writeText(t.value);setStatus('README.md copied')}catch(e){t.select();document.execCommand('copy');setStatus('README.md copied')}});
document.querySelectorAll('[data-dl]').forEach(function(b){b.addEventListener('click',async function(){await push();var a=document.createElement('a');a.href=b.getAttribute('data-dl');a.download='';document.body.appendChild(a);a.click();a.remove()})});
document.querySelectorAll('[data-open]').forEach(function(b){b.addEventListener('click',async function(){await push();window.open(b.getAttribute('data-open'),'_blank')})});
$('#save').addEventListener('click',async function(){setStatus('saving...');try{var r=await fetch('/api/save',{method:'POST',headers:{'Content-Type':'application/json'},body:JSON.stringify(cfg)});var j=await r.json();
 if(j.ok){setStatus('saved to file. Export again and git push to update GitHub.');$('#fallback').style.display='none'}
 else{setStatus('could not write file: '+j.error);$('#fallback').style.display='inline-flex'}}catch(e){setStatus('save failed');$('#fallback').style.display='inline-flex'}});

['projects','skills','timeline'].forEach(renderList);syncAll();applyAccent();refreshPlates();refreshReadme();
})();
</script></body></html>
"""


def edit_page():
    cfgj = json.dumps(STATE["cfg"]).replace("<", "\\u003c")
    return (EDIT_HTML.replace("__MONO__", MONO).replace("__SELF__", esc(SELF.name))
            .replace("__CFG__", cfgj).replace("__PRESETS__", json.dumps(PRESETS)))


# ----------------------------------------------------------------------------
# Flask app
# ----------------------------------------------------------------------------
app = Flask(__name__)
app.config["MAX_CONTENT_LENGTH"] = 25 * 1024 * 1024


def _dl(data, name, mime):
    return Response(data, mimetype=mime, headers={"Content-Disposition": 'attachment; filename="%s"' % name,
                                                  "Cache-Control": "no-store"})


@app.after_request
def _nocache(resp):
    resp.headers["Cache-Control"] = "no-store"
    return resp


@app.route("/")
def index():
    return Response(build_site(STATE["cfg"], local=True), mimetype="text/html")


@app.route("/edit")
def edit():
    return Response(edit_page(), mimetype="text/html")


@app.route("/plate/<name>.png")
def plate(name):
    if name not in PLATES:
        return Response("not found", status=404)
    cfg = STATE["cfg"]
    return Response(png_bytes(render_plate(name, cfg["theme"]["accent"], 320)), mimetype="image/png")


@app.route("/api/config", methods=["POST"])
def api_config():
    STATE["cfg"] = clean_config(request.get_json(silent=True), STATE["cfg"])
    return jsonify(ok=True)


@app.route("/api/avatar", methods=["POST"])
def api_avatar():
    f = request.files.get("photo")
    if not f:
        return jsonify(ok=False, error="no file received"), 400
    try:
        img = Image.open(f.stream)
        img.load()
        sq = square_crop(img, 512)
    except Exception as e:
        return jsonify(ok=False, error="could not read image (%s)" % type(e).__name__), 400
    STATE["avatar"] = {"source": base64.b64encode(png_bytes(sq)).decode()}
    STATE["dirty_avatar"] = True
    _CACHE.clear()
    return jsonify(ok=True)


@app.route("/api/avatar/reset", methods=["POST"])
def api_avatar_reset():
    STATE["avatar"] = {"source": ""}
    STATE["dirty_avatar"] = True
    _CACHE.clear()
    return jsonify(ok=True)


@app.route("/api/readme")
def api_readme():
    return Response(build_readme(STATE["cfg"]), mimetype="text/plain")


@app.route("/api/save", methods=["POST"])
def api_save():
    STATE["cfg"] = clean_config(request.get_json(silent=True), STATE["cfg"])
    try:
        save_source(STATE["cfg"], STATE["avatar"])
    except (OSError, ValueError, SyntaxError) as e:
        return jsonify(ok=False, error=str(e)[:200], download="/export/source.py")
    STATE["dirty_avatar"] = False
    return jsonify(ok=True)


@app.route("/export/<name>")
def export(name):
    cfg = STATE["cfg"]
    if name == "pack.zip":
        return _dl(export_zip(cfg), "github-export-pack.zip", "application/zip")
    if name == "source.py":
        try:
            return _dl(build_source(cfg, STATE["avatar"]).encode("utf-8"), SELF.name, "text/x-python")
        except Exception as e:
            return Response("could not build source: %s" % e, status=500)
    files = export_files(cfg)
    mimes = {"index.html": "text/html", "README.md": "text/markdown",
             "hero-terminal.svg": "image/svg+xml", "scanline-divider.svg": "image/svg+xml"}
    if name in files:
        return _dl(files[name], name, mimes[name])
    return Response("not found", status=404)


# ----------------------------------------------------------------------------
# CLI
# ----------------------------------------------------------------------------
def cli_export(folder):
    out = Path(folder).expanduser().resolve()
    (out / "assets").mkdir(parents=True, exist_ok=True)
    files = export_files(STATE["cfg"])
    for n, data in files.items():
        (out / n).write_bytes(data)
    for n in ("hero-terminal.svg", "scanline-divider.svg"):
        (out / "assets" / n).write_bytes(files[n])
    print("Exported to %s" % out)
    for n in files:
        print("  - " + n)
    print("  - assets/hero-terminal.svg, assets/scanline-divider.svg (copies for README.md)")


def main():
    ap = argparse.ArgumentParser(description="Hacker GitHub profile studio")
    ap.add_argument("--export", nargs="?", const="./export_out", metavar="FOLDER",
                    help="write index.html, README.md and the SVGs to FOLDER (default ./export_out) and exit")
    ap.add_argument("--port", type=int, default=5000)
    ap.add_argument("--no-browser", action="store_true")
    args = ap.parse_args()
    if args.export:
        cli_export(args.export)
        return
    url = "http://127.0.0.1:%d" % args.port
    print("github_hacker_profile running at " + url + "  (edit at /edit, Ctrl+C to stop)")
    if not args.no_browser:
        threading.Timer(1.0, lambda: webbrowser.open(url)).start()
    app.run(host="127.0.0.1", port=args.port, debug=False)


if __name__ == "__main__":
    main()

# === AVATAR_DATA_START ===
AVATAR_DATA = {'source': ''}
# === AVATAR_DATA_END ===
