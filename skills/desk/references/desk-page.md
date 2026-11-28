# Carson's Desk: the page

This file holds the web page behind Carson's Desk. The desk skill publishes it as a private page in the user's own Claude account. The page shows the user's todos, dates, and goals; it reads Todoist and the calendar only if the user allows it, and it sends nothing anywhere else.

It is kept here as text, inside the one code block below, because Carson ships as plain text files only.

## Writing it out

Copy everything inside the code block to a file named `index.html`, exactly as it is. Use a command, never retyping:

    awk '/^```html$/{f=1;next} /^```$/{f=0} f' "<this file>" > index.html

Then check the copy: it must have exactly 949 lines, its first line must be `<!DOCTYPE html>`, and its last line must be `</html>`. If it does not match, do not use it; say what happened.

If no command can be run in this session, read this file and write the block to `index.html` with the file-writing tool, changing nothing, then make the same check.

## The page

```html
<!DOCTYPE html>
<html lang="en" data-palette="navy">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Carson's Desk</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Atkinson+Hyperlegible:wght@400;700&family=Bitter:wght@500;700&display=swap" rel="stylesheet">
<style>
/* Layout idea: one calm column of large, plainly labeled panels; "needs you" first, reference last. Two columns only on wide screens. */
:root {
  --paper: #e4d5c1;
  --panel: #ffffff;
  --ink: #17231f;
  --muted: #55645e;
  --line: #d2c3ae;
  --accent: #1f5c4a;
  --accent-soft: #e2efe9;
  --warn: #8a5a00;
  --warn-soft: #fbefd2;
  --late: #a3271b;
  --late-soft: #fbe3df;
  --quill: #6b1626;
  --quill-soft: #e9cdd2;
  --display: "Bitter", Georgia, "Times New Roman", serif;
  --body: "Atkinson Hyperlegible", Verdana, "Segoe UI", sans-serif;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) {
    --paper: #1d1510; --panel: #2a1f18; --ink: #eef3f0; --muted: #a6b5ae; --line: #45362b;
    --accent: #7fd0b3; --accent-soft: #223c33; --warn: #f0c36a; --warn-soft: #3d3215; --late: #ff9f93; --late-soft: #45211c; --quill: #e08a9a; --quill-soft: #4d1f29;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] {
  --paper: #1d1510; --panel: #2a1f18; --ink: #eef3f0; --muted: #a6b5ae; --line: #45362b;
  --accent: #7fd0b3; --accent-soft: #223c33; --warn: #f0c36a; --warn-soft: #3d3215; --late: #ff9f93; --late-soft: #45211c; --quill: #e08a9a; --quill-soft: #4d1f29;
  color-scheme: dark;
}
* { box-sizing: border-box; }
html, body { margin: 0; }
body { background: var(--paper); color: var(--ink); font-family: var(--body); font-size: 19px; line-height: 1.5; }
.wrap { max-width: 1080px; margin: 0 auto; padding: 28px 20px 56px; display: flex; flex-direction: column; gap: 22px; }
header { display: flex; flex-wrap: wrap; align-items: center; gap: 8px 18px; }
.quill { flex: none; margin-right: -6px; }
h1 { font-family: var(--display); font-weight: 700; font-size: 2.1rem; margin: 0; text-wrap: balance; }
.today { color: var(--muted); font-size: 1.05rem; }
.sample { margin-left: auto; font-size: 0.85rem; font-weight: 700; color: var(--warn); background: var(--warn-soft); border-radius: 999px; padding: 4px 14px; }
.summary { background: var(--accent-soft); border-left: 6px solid var(--accent); border-radius: 8px; padding: 16px 20px; font-size: 1.2rem; }
.summary strong { font-family: var(--display); }
.grid { display: grid; gap: 22px; grid-template-columns: 1fr; }
@media (min-width: 880px) { .grid { grid-template-columns: 3fr 2fr; align-items: start; } }
.col { display: flex; flex-direction: column; gap: 22px; min-width: 0; }
section { background: var(--panel); border: 1px solid var(--line); border-radius: 12px; padding: 20px 22px; }
h2 { font-family: var(--display); font-weight: 700; font-size: 1.35rem; margin: 0 0 4px; display: flex; align-items: baseline; gap: 10px; flex-wrap: wrap; }
.count { font-family: var(--body); font-size: 0.95rem; font-weight: 400; color: var(--muted); }
.hint { color: var(--muted); font-size: 0.95rem; margin: 0 0 12px; }
ul { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; }
li { padding: 13px 0; border-top: 1px solid var(--line); display: flex; gap: 14px; align-items: flex-start; }
li:first-child { border-top: 0; }
.main { flex: 1; min-width: 0; }
.title { font-weight: 700; overflow-wrap: anywhere; }
.meta { color: var(--muted); font-size: 0.93rem; display: flex; flex-wrap: wrap; gap: 4px 12px; margin-top: 2px; }
.when { flex: none; width: 5.6em; font-weight: 700; font-variant-numeric: tabular-nums; color: var(--accent); }
.chip { flex: none; font-size: 0.85rem; font-weight: 700; border-radius: 999px; padding: 3px 12px; white-space: nowrap; background: var(--accent-soft); color: var(--accent); }
.chip.soon { background: var(--warn-soft); color: var(--warn); }
.chip.late { background: var(--late-soft); color: var(--late); }
.filters { display: flex; flex-wrap: wrap; gap: 12px 18px; margin: 6px 0 8px; }
.filters label { display: flex; flex-direction: column; gap: 3px; font-size: 0.9rem; color: var(--muted); }
select { font: inherit; font-size: 1rem; color: var(--ink); background: var(--panel); border: 2px solid var(--line); border-radius: 8px; padding: 8px 12px; min-width: 11em; }
input[type="checkbox"] { flex: none; width: 30px; height: 30px; margin: 2px 0 0; accent-color: var(--accent); cursor: pointer; }
li.done .title { text-decoration: line-through; color: var(--muted); font-weight: 400; }
li.done .chip { display: none; }
label.row { display: flex; gap: 14px; align-items: flex-start; flex: 1; min-width: 0; cursor: pointer; }
.empty { color: var(--muted); padding: 10px 0; border-top: 0; }
[hidden] { display: none !important; }
.answer { display: flex; gap: 10px; flex: none; }
button { font: inherit; font-weight: 700; font-size: 1rem; border-radius: 8px; padding: 9px 20px; min-width: 4.4em; cursor: pointer; }
button.yes { background: var(--accent); color: var(--panel); border: 2px solid var(--accent); }
button.no { background: var(--panel); color: var(--ink); border: 2px solid var(--line); }
.result { flex: none; font-weight: 700; color: var(--muted); }
#waiting li { flex-wrap: wrap; }
.toggle { display: flex; gap: 0; max-width: 100%; }
.toggle button { border-radius: 0; background: var(--panel); color: var(--ink); border: 2px solid var(--line); min-width: 7em; }
.toggle button:not(:last-child) { border-right: 0; }
.toggle button:first-child { border-radius: 8px 0 0 8px; }
.toggle button:last-child { border-radius: 0 8px 8px 0; }
@media (max-width: 480px) { .toggle button { min-width: 0; flex: 1 1 0; padding: 9px 6px; } }
.toggle button[aria-pressed="true"] { background: var(--accent); color: var(--panel); border-color: var(--accent); }
.fields { display: grid; grid-template-columns: repeat(auto-fit, minmax(220px, 1fr)); gap: 12px 24px; margin: 6px 0 12px; }
.fields label { display: flex; flex-direction: column; gap: 3px; font-size: 0.9rem; color: var(--muted); min-width: 0; }
.fields label.wide { grid-column: 1 / -1; }
input[type="text"], input[type="date"], input[type="time"] { font: inherit; font-size: 1rem; color: var(--ink); background: var(--panel); border: 2px solid var(--line); border-radius: 8px; padding: 8px 12px; width: 100%; min-width: 0; max-width: 100%; box-sizing: border-box; display: block; }
.fields select { width: 100%; min-width: 0; box-sizing: border-box; }
.actions { display: flex; flex-wrap: wrap; gap: 10px; align-items: center; }
button.plain { background: none; border: 0; color: var(--late); padding: 9px 6px; min-width: 0; text-decoration: underline; }
button.small { padding: 5px 14px; font-size: 0.92rem; min-width: 0; flex: none; }
.addbox { background: var(--paper); border-radius: 10px; padding: 14px 16px; margin-bottom: 14px; }
.addbox h3, .group { font-family: var(--body); font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.04em; color: var(--muted); margin: 0 0 6px; font-weight: 700; }
.group { margin: 18px 0 0; padding-bottom: 4px; border-bottom: 2px solid var(--line); }
li.editing { display: block; }
/* On a phone, the date chip and the Change button drop below the todo instead of squeezing it. */
#book-list .when { width: 6.2em; }
@media (max-width: 600px) { #book-list li:not(.editing) { flex-wrap: wrap; } #book-list .main { flex: 1 1 60%; }
  #all-list li:not(.editing), #todos li { flex-wrap: wrap; } #all-list label.row, #todos label.row { flex: 1 1 100%; } #all-list li .chip, #todos li .chip { margin-left: 44px; } }
.warnline { color: var(--late); font-weight: 700; }
#goals li { flex-wrap: wrap; align-items: center; gap: 10px 14px; }
#goals .gname { flex: 1 1 100%; font-weight: 700; }
#goals .boxes { display: flex; flex-wrap: wrap; gap: 10px; }
#goals .box { flex: none; width: 46px; min-width: 0; height: 46px; padding: 0; border-radius: 9px; border: 3px solid var(--accent); background: transparent; cursor: pointer; }
#goals .box[aria-pressed="true"] { background: var(--accent); }
#goals .gcount { flex: none; color: var(--muted); font-variant-numeric: tabular-nums; }
.goalnote { margin: 12px 0 0; color: var(--muted); }
.goalnote.met { color: var(--accent); font-weight: 700; }
.grid.one { grid-template-columns: 1fr; }
/* In one column (a phone), the goals go last, after today's events. */
@media (max-width: 879px) { #desk-grid > .col { display: contents; } #s-goals { order: 10; } }
footer { color: var(--muted); font-size: 0.9rem; border-top: 1px solid var(--line); padding-top: 16px; }
:focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; }
@media (max-width: 480px) { body { font-size: 18px; } .sample { margin-left: 0; } .when { width: 4.6em; } }

/* Approved scheme (2026-11-21): navy accent and quill on light brown paper. */
:root[data-palette="navy"] { --paper: #e8e0d2; --line: #d3c8b6; --accent: #1f3a5f; --accent-soft: #dfe7f1; --quill: #1f3a5f; --quill-soft: #dfe7f1; --late: #a3271b; --late-soft: #fbe3df; }
@media (prefers-color-scheme: dark) { :root[data-palette="navy"]:not([data-theme="light"]) { --paper: #1d1510; --line: #45362b; --accent: #a3c0ea; --accent-soft: #22324a; --quill: #a3c0ea; --quill-soft: #22324a; --late: #ff9f93; --late-soft: #45211c; } }
:root[data-theme="dark"][data-palette="navy"] { --paper: #1d1510; --line: #45362b; --accent: #a3c0ea; --accent-soft: #22324a; --quill: #a3c0ea; --quill-soft: #22324a; --late: #ff9f93; --late-soft: #45211c; }
</style>
</head>
<body>
<div class="wrap">
  <header>
    <svg class="quill" viewBox="0 0 64 64" width="60" height="60" aria-hidden="true">
      <path d="M52 5 C33 7 19 21 15 43 L21 44 C33 39 46 27 52 5 Z" fill="var(--quill-soft)" stroke="var(--quill)" stroke-width="2" stroke-linejoin="round"/>
      <path d="M49 9 C37 21 25 35 11 57" fill="none" stroke="var(--quill)" stroke-width="2" stroke-linecap="round"/>
      <path d="M40 13 L36 23 M45 19 L30 30 M41 29 L24 38" fill="none" stroke="var(--quill)" stroke-width="1.5" stroke-linecap="round"/>
      <path d="M5 60 C14 55 21 63 33 58" fill="none" stroke="var(--ink)" stroke-width="2" stroke-linecap="round"/>
    </svg>
    <h1>Carson's Desk</h1>
    <span class="today" id="today"></span>
    <span class="sample" id="stale" hidden></span>
  </header>

  <div class="toggle" id="tabs" role="group" aria-label="Choose a view" hidden></div>

  <div class="col" id="view-dates" hidden>
    <section aria-labelledby="h-book">
      <h2 id="h-book">All dates <span class="count" id="book-count"></span></h2>
      <p class="hint" id="book-hint">Everything in your date book from today on. Add a date, or choose Change to edit or remove one.</p>
      <div class="addbox">
        <h3>Add a date</h3>
        <form id="book-add" autocomplete="off"></form>
      </div>
      <div id="book-list"></div>
    </section>
  </div>

  <div class="col" id="view-all" hidden>
    <section aria-labelledby="h-all">
      <h2 id="h-all">All todos <span class="count" id="all-count"></span></h2>
      <p class="hint" id="all-hint">Everything on your list. Add one, tick one off, or choose Change to edit or remove it.</p>
      <div class="addbox">
        <h3>Add a todo</h3>
        <form id="add-form" autocomplete="off"></form>
      </div>
      <div class="filters">
        <label for="a-project">Show project
          <select id="a-project"></select>
        </label>
        <label for="a-who" id="a-who-label">Show person
          <select id="a-who"></select>
        </label>
      </div>
      <div id="all-list"></div>
    </section>
  </div>

  <div class="col" id="view-desk">
  <div class="summary" id="summary">Opening your desk…</div>

  <div class="grid" id="desk-grid">
    <div class="col">
      <section aria-labelledby="h-todo" id="s-todo">
        <h2 id="h-todo">To do <span class="count" id="todo-count"></span></h2>
        <p class="hint" id="todo-hint">Tick a box when something is done.</p>
        <div class="filters">
          <label for="f-project">Show project
            <select id="f-project"></select>
          </label>
          <label for="f-who">Show person
            <select id="f-who"></select>
          </label>
        </div>
        <ul id="todos"></ul>
      </section>

      <section aria-labelledby="h-wait" id="s-wait">
        <h2 id="h-wait">Waiting for your answer <span class="count" id="wait-count"></span></h2>
        <p class="hint">Things Carson suggests adding. Nothing is added until you say yes.</p>
        <ul id="waiting"></ul>
      </section>

      <section aria-labelledby="h-goals" id="s-goals" hidden>
        <h2 id="h-goals">This week's goals <span class="count" id="goals-count"></span></h2>
        <p class="hint" id="goals-hint">Tap a box when you've done one. Tap a filled box to undo it.</p>
        <ul id="goals"></ul>
        <p class="goalnote" id="goals-note" role="status"></p>
      </section>
    </div>

    <div class="col" id="col-side">
      <section aria-labelledby="h-today" id="s-today">
        <h2 id="h-today">Today and tomorrow</h2>
        <ul id="events"></ul>
        <p class="goalnote" id="events-note" role="status"></p>
      </section>

      <section aria-labelledby="h-dates" id="s-dates">
        <h2 id="h-dates">Coming up</h2>
        <p class="hint">Renewals and expirations in the next 60 days.</p>
        <ul id="dates"></ul>
      </section>

      <section aria-labelledby="h-filed" id="s-filed">
        <h2 id="h-filed">Filed this week <span class="count" id="filed-count"></span></h2>
        <ul id="filed"></ul>
      </section>
    </div>
  </div>
  </div>

  <footer><span id="updated"></span> Carson organizes and summarizes. It is not a financial, tax, legal, or medical adviser. Check dates and amounts against the original document.</footer>
</div>

<script>
// Carson's Desk. All data comes from this page's own database, written by Carson,
// except Todoist tasks, which are read live through the viewer's Todoist connection.
const el = id => document.getElementById(id);
const esc = s => String(s == null ? "" : s).replace(/[&<>"]/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;" }[c]));
const DAY = 86400000;
const today0 = () => { const d = new Date(); d.setHours(0, 0, 0, 0); return d; };
// Dates are stored as local calendar dates, "YYYY-MM-DD". Never parse them as UTC.
function parseDay(v) {
  const m = /^(\d{4})-(\d{2})-(\d{2})/.exec(String(v || ""));
  return m ? new Date(Number(m[1]), Number(m[2]) - 1, Number(m[3])) : null;
}
const dayDiff = v => { const d = parseDay(v); return d ? Math.round((d - today0()) / DAY) : null; };
const fmtDay = d => d.toLocaleDateString(undefined, { weekday: "short", month: "short", day: "numeric" });
const fmtShort = d => d.toLocaleDateString(undefined, { month: "short", day: "numeric" });
// "This week" runs through the coming Sunday: on Monday that is six days ahead, on Saturday one, on Sunday none.
const weekEnd = () => (7 - new Date().getDay()) % 7;
const todayIso = () => { const d = today0(); return d.getFullYear() + "-" + String(d.getMonth() + 1).padStart(2, "0") + "-" + String(d.getDate()).padStart(2, "0"); };

const S = { meta: null, todos: [], all: [], events: [], dates: [], filed: [], waiting: [], book: [], goals: [], goalLog: [], goalDone: {}, goalNote: "", todoNote: "", live: null, calNote: "", ready: false, view: "desk", editing: "", removing: "", dirty: false, dEditing: "", dRemoving: "" };
let db = null, mcp = null, todoistWatch = null;

function shortOf(t) { return t.short || String(t.title || "").split(",")[0].replace(/^(pay|call|book|sign and return|renew|gather|send|schedule)\s+/i, "").toLowerCase(); }

function dueChip(d) {
  if (d === null) return '<span class="chip">No date</span>';
  if (d < 0) return '<span class="chip late">Overdue</span>';
  if (d === 0) return '<span class="chip soon">Due today</span>';
  const label = "Due " + esc(fmtDay(new Date(today0().getTime() + d * DAY)));
  return '<span class="chip' + (d <= weekEnd() ? " soon" : "") + '">' + label + '</span>';
}

function fillSelect(sel, values, allLabel) {
  const keep = sel.value;
  sel.innerHTML = '<option value="">' + allLabel + '</option>' + values.map(v => '<option>' + esc(v) + '</option>').join("");
  sel.value = values.includes(keep) ? keep : "";
}

function renderTodos() {
  const app = S.meta && S.meta.todo_app;
  if (app === "none") { el("s-todo").hidden = true; renderSummary(); return; }
  el("s-todo").hidden = false;
  fillSelect(el("f-project"), [...new Set(S.todos.map(t => t.project).filter(Boolean))].sort(), "All projects");
  fillSelect(el("f-who"), [...new Set(S.todos.map(t => t.who).filter(Boolean))].sort(), "Everyone");
  const p = el("f-project").value, w = el("f-who").value;
  const rank = t => (t.done ? 100000 : 0) + (t.dueIn === null ? 50000 : t.dueIn);
  const shown = S.todos.filter(t => (!p || t.project === p) && (!w || t.who === w)).sort((a, b) => rank(a) - rank(b));
  el("todos").innerHTML = shown.length ? shown.map(t =>
    '<li class="' + (t.done ? "done" : "") + '">' +
      '<label class="row" for="t-' + esc(t.id) + '">' +
        '<input type="checkbox" id="t-' + esc(t.id) + '" data-id="' + esc(t.id) + '"' + (t.done ? " checked" : "") + '>' +
        '<span class="main"><span class="title">' + esc(t.title) + '</span>' +
        '<span class="meta">' + [t.project, t.who, t.from ? "From: " + t.from : ""].filter(Boolean).map(x => '<span>' + esc(x) + '</span>').join("") + '</span></span>' +
      '</label>' + dueChip(t.dueIn) +
    '</li>').join("") : '<li class="empty">' + esc(S.todoNote || "Nothing to do here.") + '</li>';
  el("todo-count").textContent = S.todos.filter(t => !t.done).length + " open";
  renderSummary();
}

function renderSummary() {
  if (!S.ready) return;
  const h = new Date().getHours();
  const hello = (h < 12 ? "Good morning" : h < 18 ? "Good afternoon" : "Good evening") + (S.meta && S.meta.name ? ", " + S.meta.name : "") + ".";
  const open = S.todos.filter(t => !t.done);
  const names = list => list.map(shortOf).join(", ");
  const late = open.filter(t => t.dueIn !== null && t.dueIn < 0);
  const due = open.filter(t => t.dueIn === 0);
  const ev = eventSource().filter(e => dayDiff(e.day) === 0);
  const parts = [];
  if (late.length) parts.push("Overdue: " + names(late) + ".");
  if (due.length) parts.push("Due today: " + names(due) + ".");
  if (ev.length) parts.push("Today: " + ev.map(e => (e.short || e.title) + (e.time ? " at " + e.time : "")).join(", ") + ".");
  el("summary").innerHTML = "<strong>" + esc(hello) + "</strong> " + esc(parts.length ? parts.join(" ") : "Nothing needs you today.");
}

// With Carson's own date book, today's and tomorrow's events are read from the book, so a date added on this page shows at once.
// With Google Calendar or Outlook the page reads the calendar itself (S.live); until it answers, or if it can't, the copy Carson wrote at the last refresh is shown.
const eventSource = () => (S.meta && S.meta.calendar_app === "datebook") ? S.book : (S.live || S.events);
function renderEvents() {
  const rows = eventSource().map(e => ({ e, d: dayDiff(e.day) })).filter(x => x.d === 0 || x.d === 1)
    .sort((a, b) => a.d - b.d || String(a.e.sort || a.e.time || "").localeCompare(String(b.e.sort || b.e.time || "")));
  el("events").innerHTML = rows.length ? rows.map(({ e, d }) =>
    '<li><span class="when">' + (d === 0 ? "Today" : "Tomorrow") + (e.time ? '<br>' + esc(e.time) : "") + '</span>' +
    '<span class="main"><span class="title">' + esc(e.title) + '</span>' + (e.where ? '<span class="meta"><span>' + esc(e.where) + '</span></span>' : "") + '</span></li>').join("")
    : '<li class="empty">Nothing on the calendar.</li>';
  el("events-note").textContent = S.calNote || "";
  renderSummary();
}

function renderDates() {
  const rows = S.dates.map(x => ({ x, d: dayDiff(x.day) })).filter(r => r.d !== null && r.d >= 0 && r.d <= 60).sort((a, b) => a.d - b.d);
  el("dates").innerHTML = rows.length ? rows.map(({ x, d }) =>
    '<li><span class="when">' + esc(fmtShort(parseDay(x.day))) + '</span>' +
    '<span class="main"><span class="title">' + esc(x.what) + '</span><span class="meta"><span>' + (d === 0 ? "Today" : d === 1 ? "Tomorrow" : "In " + d + " days") + '</span></span></span></li>').join("")
    : '<li class="empty">Nothing in the next 60 days.</li>';
}

function renderFiled() {
  const rows = S.filed.map(x => ({ x, d: dayDiff(x.day) })).filter(r => r.d !== null && r.d <= 0 && r.d >= -7).sort((a, b) => b.d - a.d);
  el("filed").innerHTML = rows.length ? rows.map(({ x }) =>
    '<li><span class="main"><span class="title">' + esc(x.title) + '</span><span class="meta"><span>In ' + esc(x.where) + '</span><span>' + esc(fmtDay(parseDay(x.day))) + '</span></span></span></li>').join("")
    : '<li class="empty">Nothing filed this week.</li>';
  el("filed-count").textContent = rows.length ? rows.length + (rows.length === 1 ? " document" : " documents") : "";
}

function answerText(w) {
  if (w.answer === "no") return "Dropped";
  if (w.answer === "yes") return w.added ? (w.kind === "event" ? "Added to your calendar" : "Added to your list") : "Approved. Carson will add it.";
  return "";
}

function renderWaiting() {
  el("s-wait").hidden = S.waiting.length === 0;
  el("waiting").innerHTML = S.waiting.map(w =>
    '<li><span class="when">' + (w.kind === "event" ? "Calendar" : "Todo") + '</span>' +
    '<span class="main"><span class="title">' + esc(w.title) + '</span><span class="meta">' + [w.detail, w.from ? "From: " + w.from : ""].filter(Boolean).map(x => '<span>' + esc(x) + '</span>').join("") + '</span></span>' +
    (w.answer
      ? '<span class="result">' + esc(answerText(w)) + '</span>'
      : '<span class="answer"><button type="button" class="yes" data-id="' + esc(w.id) + '" data-a="yes" aria-label="Yes, add ' + esc(w.title) + '">Yes</button>' +
        '<button type="button" class="no" data-id="' + esc(w.id) + '" data-a="no" aria-label="No, drop ' + esc(w.title) + '">No</button></span>') +
    '</li>').join("");
  const left = S.waiting.filter(w => !w.answer).length;
  el("wait-count").textContent = left ? left + (left === 1 ? " suggestion" : " suggestions") : "all answered";
}

// ---- which sections this person wants, and their weekly goals
// "To do" and "Waiting for your answer" always show. The rest are the person's choice; with no choice recorded, everything but goals shows.
function wants(key) {
  const list = S.meta && Array.isArray(S.meta.sections) ? S.meta.sections : null;
  return list ? list.includes(key) : key !== "goals";
}
function renderSections() {
  [["goals", "s-goals"], ["events", "s-today"], ["dates", "s-dates"], ["filed", "s-filed"]].forEach(p => { el(p[1]).hidden = !wants(p[0]); });
  const side = ["s-today", "s-dates", "s-filed"].some(id => !el(id).hidden);
  el("col-side").hidden = !side;
  el("desk-grid").classList.toggle("one", !side);
}
const localDay = d => d.getFullYear() + "-" + String(d.getMonth() + 1).padStart(2, "0") + "-" + String(d.getDate()).padStart(2, "0");
// The week runs Monday to Sunday.
function weekStart() { const d = new Date(); d.setHours(0, 0, 0, 0); d.setDate(d.getDate() - ((d.getDay() + 6) % 7)); return localDay(d); }
function goalMarks(goalId) {
  const from = weekStart();
  return S.goalLog.filter(x => x.goal === goalId && x.removed !== true && typeof x.day === "string" && x.day >= from)
    .sort((a, b) => String(a.at || a.day).localeCompare(String(b.at || b.day)));
}
// A goal can be tied to a recurring Todoist task; each time that task is ticked in Todoist this week counts as one.
function goalFromTodoist(goalId) { return (S.goalDone[goalId] || []).length; }
let goalWatches = {};
function watchGoalTasks() {
  if (!mcp || !S.meta || !wants("goals")) return;
  const server = S.meta.todoist_server || "Todoist";
  const d = new Date(weekStart() + "T00:00:00");
  S.goals.forEach(g => {
    const taskId = String(g.todoist_task_id || "");
    const key = g.id + ":" + taskId + ":" + weekStart();
    if (!taskId || goalWatches[key]) return;
    goalWatches[key] = mcp.watchTool(server, "find-activity", { objectType: "task", eventType: "completed", objectId: taskId, dateFrom: d.toISOString(), limit: 50 }, ev => {
      if (ev.type === "error") { S.goalNote = "Your Todoist ticks can't be counted right now. You can still tap the boxes." + detail(ev.error); renderGoals(); return; }
      const p = ev.result && ev.result.payload;
      const events = p && Array.isArray(p.events) ? p.events : [];
      const from = weekStart();
      S.goalDone[g.id] = events.filter(x => x && x.eventType === "completed" && String(x.objectId) === taskId && x.eventDate && localDay(new Date(x.eventDate)) >= from).map(x => String(x.id));
      S.goalNote = ""; renderGoals();
    }, { refetchInterval: 120000 });
  });
}
function renderGoals() {
  if (!wants("goals")) return;
  const goals = S.goals.filter(g => g.name && Number(g.target) > 0).sort((a, b) => (Number(a.order) || 0) - (Number(b.order) || 0) || String(a.name).localeCompare(String(b.name)));
  let done = 0, total = 0;
  el("goals").innerHTML = goals.length ? goals.map(g => {
    const target = Math.min(14, Math.round(Number(g.target))), n = goalMarks(g.id).length + goalFromTodoist(g.id);
    done += Math.min(n, target); total += target;
    let boxes = "";
    for (let i = 0; i < target; i++) {
      const on = i < n;
      boxes += '<button type="button" class="box" data-goal="' + esc(g.id) + '" data-on="' + (on ? "1" : "0") + '" aria-pressed="' + on + '" aria-label="' + esc(g.name) + " " + (i + 1) + " of " + target + (on ? ", done. Tap to undo" : ", not done yet") + '"></button>';
    }
    return '<li><span class="gname">' + esc(g.name) + '</span><span class="boxes">' + boxes + '</span><span class="gcount">' + n + " of " + target + '</span></li>';
  }).join("") : '<li class="empty">No goals yet. Tell Carson what you would like to do each week.</li>';
  el("goals-count").textContent = total ? done + " of " + total : "";
  if (goals.some(g => g.todoist_task_id)) el("goals-hint").textContent = "Tick the task in Todoist and a box fills here, or tap a box yourself. Tap a filled box to undo a tap.";
  const left = (7 - new Date().getDay()) % 7 + 1;
  const note = el("goals-note");
  const met = total > 0 && done >= total;
  note.classList.toggle("met", met);
  note.textContent = S.goalNote ? S.goalNote : !total ? "" : met ? "All done for the week." : (total - done) + " to go. " + (left === 1 ? "Today is the last day of the week." : left + " days left this week, counting today.");
}
async function tapGoal(goalId, on) {
  try {
    if (on) {
      const marks = goalMarks(goalId);
      const last = marks[marks.length - 1];
      // Marked as removed, not erased, so Carson can take it out of the record at its next refresh.
      if (last) await db.doc("goal_log/" + last.id).update({ removed: true, changed_at: stamp() });
      else { el("goals-note").classList.remove("met"); el("goals-note").textContent = "That one was ticked in Todoist. To undo it, un-tick the task there."; }
    } else {
      const id = "u-" + Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
      await db.doc("goal_log/" + id).set({ goal: goalId, day: localDay(new Date()), by: "user", at: stamp() });
    }
  } catch (e) { el("goals-note").textContent = "That couldn't be saved. Please try again in a moment."; }
}

function renderMeta() {
  const m = S.meta;
  const d = m && m.updated_at ? new Date(m.updated_at) : null;
  const ok = d && !isNaN(d);
  el("updated").textContent = ok ? "Last updated by Carson " + d.toLocaleString(undefined, { weekday: "short", month: "short", day: "numeric", hour: "numeric", minute: "2-digit" }) + "." : "";
  const old = ok && (Date.now() - d.getTime()) > 36 * 3600000;
  el("stale").hidden = !old;
  if (old) el("stale").textContent = "May be out of date. Tell Carson: refresh my desk";
}

// ---- todos from Carson's own list (this page's database)
function useListTodos(snap) {
  // Everything on the list, except what the user removed (Carson clears those away at its next refresh).
  S.all = snap.docs.map(doc => { const t = doc.data() || {}; return {
    id: doc.id, title: t.title, short: t.short, project: t.project || "", who: t.who || "", from: t.from || "", due: t.due || "",
    dueIn: t.due ? dayDiff(t.due) : null, done: t.status === "done", doneAt: t.done_at || "", removed: t.removed === true }; })
    .filter(t => !t.removed && t.title);
  // The Desk shows only what is overdue or due through the coming Sunday (and what was ticked today).
  const open = S.all.filter(t => !t.done);
  S.todos = S.all.filter(t => t.done ? t.doneAt === todayIso() : (t.dueIn !== null && t.dueIn <= weekEnd()));
  const later = open.length - S.todos.filter(t => !t.done).length;
  el("todo-hint").textContent = "Tick a box when something is done." + (later > 0 ? " " + later + (later === 1 ? " more todo is" : " more todos are") + " due later or have no date. See All todos." : "");
  S.todoNote = "";
  renderTodos();
  renderAll();
}

// ---- the All todos view (Carson's own list only): add, change, tick, remove
const stamp = () => new Date().toISOString();
const clean = (v, max) => String(v == null ? "" : v).replace(/\s+/g, " ").trim().slice(0, max);
function fieldsHtml(t, prefix) {
  const people = S.meta && Array.isArray(S.meta.people) ? S.meta.people : [];
  const projects = [...new Set(S.all.map(x => x.project).filter(Boolean))].sort();
  return '<div class="fields">' +
    '<label class="wide" for="' + prefix + '-title">What needs doing<input type="text" id="' + prefix + '-title" name="title" maxlength="200" value="' + esc(t.title || "") + '"></label>' +
    '<label for="' + prefix + '-due">Due date (optional)<input type="date" id="' + prefix + '-due" name="due" value="' + esc(t.due || "") + '"></label>' +
    '<label for="' + prefix + '-project">Project (optional)<input type="text" id="' + prefix + '-project" name="project" maxlength="60" list="project-names" value="' + esc(t.project || "") + '"></label>' +
    (people.length > 1 ? '<label for="' + prefix + '-who">For<select id="' + prefix + '-who" name="who"><option value="">No one in particular</option>' +
      people.map(n => '<option' + (n === t.who ? " selected" : "") + '>' + esc(n) + '</option>').join("") + '</select></label>' : "") +
    '</div><datalist id="project-names">' + projects.map(n => '<option value="' + esc(n) + '">').join("") + '</datalist>';
}
function readForm(form) {
  const v = n => form.elements[n] ? form.elements[n].value : "";
  const due = /^\d{4}-\d{2}-\d{2}$/.test(v("due")) ? v("due") : "";
  return { title: clean(v("title"), 200), due, project: clean(v("project"), 60), who: clean(v("who"), 60) };
}
function renderAddForm() {
  el("add-form").innerHTML = fieldsHtml({}, "add") + '<div class="actions"><button type="submit" class="yes">Add</button><span class="warnline" id="add-note" role="status"></span></div>';
}
function rowHtml(t) {
  if (S.editing === t.id) {
    return '<li class="editing"><form data-form="' + esc(t.id) + '" autocomplete="off">' + fieldsHtml(t, "e") +
      (S.removing === t.id
        ? '<div class="actions"><span class="warnline">Remove this todo from your list?</span><button type="button" class="yes" data-do="remove-yes">Yes, remove it</button><button type="button" class="no" data-do="remove-no">Keep it</button></div>'
        : '<div class="actions"><button type="submit" class="yes">Save</button><button type="button" class="no" data-do="cancel">Cancel</button><button type="button" class="plain" data-do="remove">Remove this todo</button><span class="warnline" id="edit-note" role="status"></span></div>') +
      '</form></li>';
  }
  return '<li class="' + (t.done ? "done" : "") + '">' +
    '<label class="row" for="a-' + esc(t.id) + '">' +
      '<input type="checkbox" id="a-' + esc(t.id) + '" data-id="' + esc(t.id) + '"' + (t.done ? " checked" : "") + '>' +
      '<span class="main"><span class="title">' + esc(t.title) + '</span>' +
      '<span class="meta">' + [t.project, t.who, t.from ? "From: " + t.from : ""].filter(Boolean).map(x => '<span>' + esc(x) + '</span>').join("") + '</span></span>' +
    '</label>' + dueChip(t.dueIn) +
    '<button type="button" class="no small" data-edit="' + esc(t.id) + '" aria-label="Change ' + esc(t.title) + '">Change</button>' +
  '</li>';
}
function renderAll(force) {
  if (!S.meta || S.meta.todo_app !== "list") return;
  // Don't redraw underneath someone who is typing in the edit form.
  if (S.editing && !force) { S.dirty = true; return; }
  S.dirty = false;
  if (S.editing && !S.all.some(t => t.id === S.editing)) { S.editing = ""; S.removing = ""; }
  const people = Array.isArray(S.meta.people) ? S.meta.people : [];
  el("a-who-label").hidden = people.length <= 1;
  fillSelect(el("a-project"), [...new Set(S.all.map(t => t.project).filter(Boolean))].sort(), "All projects");
  fillSelect(el("a-who"), [...new Set(S.all.map(t => t.who).filter(Boolean))].sort(), "Everyone");
  const p = el("a-project").value, w = el("a-who").value;
  const shown = S.all.filter(t => (!p || t.project === p) && (!w || t.who === w));
  const by = (a, b) => (a.dueIn === null ? 1e6 : a.dueIn) - (b.dueIn === null ? 1e6 : b.dueIn) || String(a.title).localeCompare(String(b.title));
  const open = shown.filter(t => !t.done).sort(by);
  const groups = [
    ["Overdue", open.filter(t => t.dueIn !== null && t.dueIn < 0)],
    ["Due this week", open.filter(t => t.dueIn !== null && t.dueIn >= 0 && t.dueIn <= weekEnd())],
    ["Later", open.filter(t => t.dueIn !== null && t.dueIn > weekEnd())],
    ["No date", open.filter(t => t.dueIn === null)],
    ["Done", shown.filter(t => t.done).sort((a, b) => String(b.doneAt).localeCompare(String(a.doneAt)))]
  ].filter(g => g[1].length);
  el("all-list").innerHTML = groups.length
    ? groups.map(g => '<h3 class="group">' + esc(g[0]) + '</h3><ul>' + g[1].map(rowHtml).join("") + '</ul>').join("")
    : '<ul><li class="empty">Nothing on your list yet. Add one above, or ask Carson.</li></ul>';
  const n = S.all.filter(t => !t.done).length;
  el("all-count").textContent = n + " open";
  if (!el("add-form").innerHTML) renderAddForm();
}
function showView(v) {
  S.view = v;
  el("view-desk").hidden = v !== "desk";
  el("view-all").hidden = v !== "all";
  el("view-dates").hidden = v !== "dates";
  el("tabs").querySelectorAll("button").forEach(b => b.setAttribute("aria-pressed", String(b.dataset.view === v)));
}
// "All todos" is for Carson's own list, "All dates" for Carson's own date book. People who use Todoist or a calendar app change things there.
function renderTabs() {
  const views = [["desk", "My desk"]];
  if (S.meta && S.meta.todo_app === "list") views.push(["all", "All todos"]);
  if (S.meta && S.meta.calendar_app === "datebook") views.push(["dates", "All dates"]);
  el("tabs").hidden = views.length < 2;
  el("tabs").innerHTML = views.map(v => '<button type="button" data-view="' + v[0] + '" aria-pressed="false">' + v[1] + '</button>').join("");
  showView(views.some(v => v[0] === S.view) ? S.view : "desk");
}

// ---- the All dates view (Carson's own date book only): add, change, remove
function fmtTime(v) {
  const m = /^(\d{1,2}):(\d{2})$/.exec(String(v || ""));
  if (!m) return "";
  const h = Number(m[1]);
  return ((h + 11) % 12 + 1) + ":" + m[2] + (h < 12 ? " am" : " pm");
}
function useBook(snap) {
  // Everything from today on, except what the user removed (Carson clears those away at its next refresh).
  S.book = snap.docs.map(doc => { const e = doc.data() || {}; const sort = /^\d{2}:\d{2}$/.test(e.sort || "") ? e.sort : ""; return {
    id: doc.id, day: e.day || "", sort, time: sort ? fmtTime(sort) : (e.time || ""), title: e.title, short: e.short || "", where: e.where || "", from: e.from || "", removed: e.removed === true }; })
    .filter(e => !e.removed && e.title && dayDiff(e.day) !== null && dayDiff(e.day) >= 0)
    .sort((a, b) => a.day.localeCompare(b.day) || (a.sort || "99").localeCompare(b.sort || "99") || String(a.title).localeCompare(String(b.title)));
  renderEvents();
  renderBook();
}
function bookFields(e, prefix) {
  return '<div class="fields">' +
    '<label class="wide" for="' + prefix + '-title">What is happening<input type="text" id="' + prefix + '-title" name="title" maxlength="200" value="' + esc(e.title || "") + '"></label>' +
    '<label for="' + prefix + '-day">Day<input type="date" id="' + prefix + '-day" name="day" value="' + esc(e.day || "") + '"></label>' +
    '<label for="' + prefix + '-time">Time (optional)<input type="time" id="' + prefix + '-time" name="time" value="' + esc(e.sort || "") + '"></label>' +
    '<label class="wide" for="' + prefix + '-where">Where (optional)<input type="text" id="' + prefix + '-where" name="where" maxlength="100" value="' + esc(e.where || "") + '"></label>' +
    '</div>';
}
function readBookForm(form) {
  const v = n => form.elements[n] ? form.elements[n].value : "";
  const day = /^\d{4}-\d{2}-\d{2}$/.test(v("day")) ? v("day") : "";
  const sort = /^\d{2}:\d{2}$/.test(v("time")) ? v("time") : "";
  return { title: clean(v("title"), 200), day, sort, time: fmtTime(sort), where: clean(v("where"), 100) };
}
function bookProblem(e) {
  if (!e.title) return "Please say what is happening.";
  if (!e.day) return "Please choose the day.";
  if (dayDiff(e.day) < 0) return "That day has passed. Please choose today or a later day.";
  return "";
}
function renderBookAdd() {
  el("book-add").innerHTML = bookFields({}, "dadd") + '<div class="actions"><button type="submit" class="yes">Add</button><span class="warnline" id="dadd-note" role="status"></span></div>';
}
function bookRow(e) {
  if (S.dEditing === e.id) {
    return '<li class="editing"><form data-form="' + esc(e.id) + '" autocomplete="off">' + bookFields(e, "de") +
      (S.dRemoving === e.id
        ? '<div class="actions"><span class="warnline">Remove this date from your date book?</span><button type="button" class="yes" data-do="remove-yes">Yes, remove it</button><button type="button" class="no" data-do="remove-no">Keep it</button></div>'
        : '<div class="actions"><button type="submit" class="yes">Save</button><button type="button" class="no" data-do="cancel">Cancel</button><button type="button" class="plain" data-do="remove">Remove this date</button><span class="warnline" id="de-note" role="status"></span></div>') +
      '</form></li>';
  }
  const d = dayDiff(e.day);
  return '<li><span class="when">' + esc(d === 0 ? "Today" : d === 1 ? "Tomorrow" : fmtDay(parseDay(e.day))) + (e.time ? '<br>' + esc(e.time) : "") + '</span>' +
    '<span class="main"><span class="title">' + esc(e.title) + '</span>' +
    '<span class="meta">' + [e.where, e.from ? "From: " + e.from : ""].filter(Boolean).map(x => '<span>' + esc(x) + '</span>').join("") + '</span></span>' +
    '<button type="button" class="no small" data-edit="' + esc(e.id) + '" aria-label="Change ' + esc(e.title) + '">Change</button>' +
  '</li>';
}
function renderBook(force) {
  if (!S.meta || S.meta.calendar_app !== "datebook") return;
  // Don't redraw underneath someone who is typing in the edit form.
  if (S.dEditing && !force) return;
  if (S.dEditing && !S.book.some(e => e.id === S.dEditing)) { S.dEditing = ""; S.dRemoving = ""; }
  const months = [];
  S.book.forEach(e => {
    const name = parseDay(e.day).toLocaleDateString(undefined, { month: "long", year: "numeric" });
    if (!months.length || months[months.length - 1][0] !== name) months.push([name, []]);
    months[months.length - 1][1].push(e);
  });
  el("book-list").innerHTML = months.length
    ? months.map(g => '<h3 class="group">' + esc(g[0]) + '</h3><ul>' + g[1].map(bookRow).join("") + '</ul>').join("")
    : '<ul><li class="empty">Nothing in your date book yet. Add a date above, or ask Carson.</li></ul>';
  el("book-count").textContent = S.book.length + " coming";
  if (!el("book-add").innerHTML) renderBookAdd();
}
async function addDate(form) {
  const e = readBookForm(form), note = el("dadd-note"), why = bookProblem(e);
  if (why) { note.textContent = why; return; }
  const id = "u-" + Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
  try {
    await db.doc("book/" + id).set(Object.assign({ short: "", from: "", by: "user", changed_at: stamp() }, e));
    renderBookAdd();
  } catch (err) { note.textContent = "That couldn't be saved. Please try again in a moment."; }
}
async function saveDate(id, form) {
  const e = readBookForm(form), note = el("de-note"), why = bookProblem(e);
  if (why) { if (note) note.textContent = why; return; }
  try {
    await db.doc("book/" + id).update(Object.assign({ changed_at: stamp() }, e));
    S.dEditing = ""; S.dRemoving = ""; renderBook(true);
  } catch (err) { if (note) note.textContent = "That couldn't be saved. Please try again in a moment."; }
}
async function removeDate(id) {
  try {
    // Marked as removed, not erased: Carson takes it out of the date book file at its next refresh.
    await db.doc("book/" + id).update({ removed: true, changed_at: stamp() });
    S.dEditing = ""; S.dRemoving = ""; renderBook(true);
  } catch (err) { S.dRemoving = ""; renderBook(true); el("book-hint").textContent = "That couldn't be removed. Please try again in a moment."; }
}
async function addTodo(form) {
  const t = readForm(form), note = el("add-note");
  if (!t.title) { note.textContent = "Please say what needs doing."; return; }
  const id = "u-" + Date.now().toString(36) + Math.random().toString(36).slice(2, 6);
  try {
    await db.doc("todos/" + id).set(Object.assign({ short: "", from: "", status: "open", done_at: "", by: "user", changed_at: stamp() }, t));
    renderAddForm();
  } catch (e) { note.textContent = "That couldn't be saved. Please try again in a moment."; }
}
async function saveTodo(id, form) {
  const t = readForm(form), note = el("edit-note");
  if (!t.title) { if (note) note.textContent = "Please say what needs doing."; return; }
  try {
    await db.doc("todos/" + id).update(Object.assign({ changed_at: stamp() }, t));
    S.editing = ""; S.removing = ""; renderAll(true);
  } catch (e) { if (note) note.textContent = "That couldn't be saved. Please try again in a moment."; }
}
async function removeTodo(id) {
  try {
    // Marked as removed, not erased: Carson takes it off the list file at its next refresh.
    await db.doc("todos/" + id).update({ removed: true, changed_at: stamp() });
    S.editing = ""; S.removing = ""; renderAll(true);
  } catch (e) { S.removing = ""; renderAll(true); el("all-hint").textContent = "That couldn't be removed. Please try again in a moment."; }
}

// ---- todos from Todoist, live
function mcpMessage(e) {
  const c = e && e.code;
  if (c === "needs_reauth") return "Your Todoist connection needs renewing. Reconnect Todoist in Claude's settings.";
  if (c === "server_not_connected" || c === "selection_required") return "Todoist isn't connected for this page. Add Todoist in Claude's settings.";
  if (c === "not_in_manifest" || c === "approval_required" || c === "consent_required" || c === "blocked_by_policy") return "This page isn't allowed to read your Todoist yet. Reload the page and choose Allow.";
  return "Your Todoist tasks can't be read right now. Reloading this page usually brings them back." + detail(e);
}
// A short technical note, so a problem can be reported exactly.
function detail(e) { const c = e && (e.code || e.name || e.message); return c ? " (Detail: " + String(c).slice(0, 80) + ")" : ""; }
// Google Calendar or Outlook, read live: today and tomorrow from each calendar Carson named in desk/meta.
let calWatches = null, calDay = "";
const liveCalendar = () => !!S.meta && (S.meta.calendar_app === "google" || S.meta.calendar_app === "outlook") && Array.isArray(S.meta.calendar_ids) && S.meta.calendar_ids.length > 0;
const isoLocal = d => localDay(d) + "T00:00:00";
function calPayload(p) {
  if (typeof p === "string") { try { p = JSON.parse(p); } catch (e) { return null; } }
  if (p && !Array.isArray(p.events) && Array.isArray(p.content)) { const t = p.content.find(c => c && typeof c.text === "string"); if (t) { try { p = JSON.parse(t.text); } catch (e) { return null; } } }
  return p && Array.isArray(p.events) ? p.events : null;
}
function calRows(events) {
  const out = [], t0 = today0(), days = [0, 1].map(n => localDay(new Date(t0.getFullYear(), t0.getMonth(), t0.getDate() + n)));
  events.forEach(e => {
    if (!e || e.status === "cancelled" || !e.start) return;
    const title = String(e.summary || "(No title)"), where = String(e.location || "");
    if (e.start.date) {
      // All day. The end date is the day after the last day.
      const from = String(e.start.date).slice(0, 10), to = String((e.end && e.end.date) || "").slice(0, 10);
      days.forEach(d => { if (d >= from && (to ? d < to : d === from)) out.push({ day: d, sort: "", time: "", title, short: title, where }); });
    } else if (e.start.dateTime) {
      const st = new Date(e.start.dateTime), en = e.end && e.end.dateTime ? new Date(e.end.dateTime) : st;
      if (isNaN(st)) return;
      const day = localDay(st);
      const sort = String(st.getHours()).padStart(2, "0") + ":" + String(st.getMinutes()).padStart(2, "0");
      if (days.includes(day)) out.push({ day, sort, time: fmtTime(sort), title, short: title, where });
      else if (day < days[0] && en > t0) out.push({ day: days[0], sort: "", time: "", title, short: title, where });
    }
  });
  return out;
}
// Outlook answers with one object per event (subject, start, end, isAllDay) and a closing count. The shape it reaches the page in
// isn't fixed, so events are looked for wherever they are. Returns null when the answer can't be understood.
function outlookEvents(p) {
  const out = []; let known = false;
  const walk = (v, depth) => {
    if (v == null || depth > 6) return;
    if (typeof v === "string") {
      const t = v.trim(); if (!t || (t[0] !== "{" && t[0] !== "[")) return;
      try { walk(JSON.parse(t), depth + 1); return; } catch (e) {}
      t.split(/\n+(?=\{)|(?<=\})\s*(?=\{"(?:uri|totalResultCount|nextOffset)")/).forEach(part => { try { walk(JSON.parse(part), depth + 1); } catch (e) {} });
      return;
    }
    if (Array.isArray(v)) { known = true; v.forEach(x => walk(x, depth + 1)); return; }
    if (typeof v !== "object") return;
    if (v.start && typeof v.subject !== "undefined") { known = true; out.push(v); return; }
    if (typeof v.totalResultCount !== "undefined" || typeof v.nextOffset !== "undefined") { known = true; return; }
    ["content", "events", "value", "results", "items", "text"].forEach(k => { if (typeof v[k] !== "undefined") walk(v[k], depth + 1); });
  };
  walk(p, 0);
  return known ? out : null;
}
// Outlook gives a wall-clock time and the zone it is in: UTC, or the mailbox's own zone, which is taken to be the viewer's.
function outlookTime(x) {
  const m = /^(\d{4})-(\d{2})-(\d{2})T(\d{2}):(\d{2})/.exec(String((x && x.dateTime) || "")); if (!m) return null;
  const n = m.slice(1).map(Number);
  return /^(utc|z|gmt)$/i.test(String(x.timeZone || "")) ? new Date(Date.UTC(n[0], n[1] - 1, n[2], n[3], n[4])) : new Date(n[0], n[1] - 1, n[2], n[3], n[4]);
}
function outlookRows(events) {
  return calRows(events.map(e => {
    if (!e || e.isCancelled === true) return null;
    const base = { summary: e.subject, location: typeof e.location === "string" ? e.location : "" };
    // An all-day event's date is its own; it is never moved through a time zone.
    if (e.isAllDay === true) return Object.assign(base, { start: { date: String(e.start.dateTime || "").slice(0, 10) }, end: { date: String((e.end && e.end.dateTime) || "").slice(0, 10) } });
    const st = outlookTime(e.start), en = outlookTime(e.end);
    return st ? Object.assign(base, { start: { dateTime: st.toISOString() }, end: { dateTime: (en || st).toISOString() } }) : null;
  }));
}
function calMessage(e) {
  const c = e && e.code;
  const name = S.meta && S.meta.calendar_app === "outlook" ? "Outlook" : "Google Calendar";
  if (c === "needs_reauth") return "Your " + name + " connection needs renewing. Reconnect it in Claude's settings.";
  if (c === "server_not_connected" || c === "selection_required") return name + " isn't connected for this page. Add it in Claude's settings.";
  if (c === "not_in_manifest" || c === "approval_required" || c === "consent_required" || c === "blocked_by_policy") return "This page isn't allowed to read your calendar yet. Reload the page and choose Allow.";
  return "Your calendar can't be read right now." + detail(e);
}
function startCalendar() {
  if (!mcp || !S.meta || !liveCalendar()) return;
  const outlook = S.meta.calendar_app === "outlook";
  const cals = S.meta.calendar_ids.filter(c => c && (c.id || outlook)).slice(0, 10);
  if (!cals.length) return;
  // Start once a day: the window read is today and tomorrow, so a page left open over midnight asks again.
  if (calWatches && calDay === todayIso()) return;
  if (calWatches) calWatches.forEach(u => { try { if (typeof u === "function") u(); else if (u && typeof u.unsubscribe === "function") u.unsubscribe(); } catch (e) {} });
  calDay = todayIso();
  const server = S.meta.calendar_server || (outlook ? "Microsoft 365" : "Google Calendar");
  const t0 = today0(), end = new Date(t0.getFullYear(), t0.getMonth(), t0.getDate() + 2);
  const sets = {}, bad = {}, day = calDay;
  const merge = () => {
    if (day !== calDay) return;
    const keys = Object.keys(sets);
    const copy = S.meta.updated_at ? " Showing Carson's copy from " + fmtDay(new Date(S.meta.updated_at)) + "." : "";
    if (!keys.length) { S.live = null; const k = Object.keys(bad)[0]; S.calNote = k ? calMessage(bad[k]) + copy : ""; renderEvents(); return; }
    const seen = new Set(), out = [];
    keys.forEach(k => sets[k].forEach(r => { const id = r.day + "|" + r.sort + "|" + r.title; if (!seen.has(id)) { seen.add(id); out.push(r); } }));
    S.live = out;
    const k = Object.keys(bad).find(x => !sets[x]);
    S.calNote = k ? "One calendar couldn't be read. " + calMessage(bad[k]) : "";
    renderEvents();
  };
  // Outlook: a little wider than the two days, so no zone's all-day events are missed; the rows are then kept by their own day.
  const input = c => {
    if (!outlook) return { calendarId: String(c.id), startTime: isoLocal(t0), endTime: isoLocal(end), orderBy: "startTime", pageSize: 50 };
    const inp = { query: "*", afterDateTime: new Date(t0.getTime() - 12 * 3600000).toISOString(), beforeDateTime: new Date(end.getTime() + 14 * 3600000).toISOString(), order: "oldest", limit: 25 };
    if (c.name) inp.calendarName = String(c.name);
    return inp;
  };
  calWatches = cals.map((c, i) => mcp.watchTool(server, outlook ? "outlook_calendar_search" : "list_events", input(c), ev => {
    const key = String(c.id || c.name || i);
    if (ev.type === "error") {
      bad[key] = ev.error || {};
      const code = ev.error && ev.error.code;
      if (["needs_reauth", "server_not_connected", "blocked_by_policy", "approval_required", "not_in_manifest"].includes(code)) delete sets[key];
      merge(); return;
    }
    const pay = ev.result && ev.result.payload;
    const events = outlook ? outlookEvents(pay) : calPayload(pay);
    if (!events) { bad[key] = { code: "unreadable answer" }; merge(); return; }
    delete bad[key]; sets[key] = outlook ? outlookRows(events) : calRows(events); merge();
  }, { refetchInterval: 300000 }));
}
setInterval(() => { try { if (calWatches && calDay !== todayIso()) { startCalendar(); renderEvents(); renderTodos(); } } catch (e) {} }, 600000);

function startTodoist() {
  if (todoistWatch || !mcp || !S.meta) return;
  const server = S.meta.todoist_server || "Todoist";
  const people = Array.isArray(S.meta.people) ? S.meta.people : [];
  const input = { projectId: String(S.meta.todoist_project_id || ""), limit: 100 };
  if (!input.projectId) { S.todoNote = "Carson hasn't recorded which Todoist project to show yet."; renderTodos(); return; }
  const sets = {};
  let answered = false;
  S.todoNote = "Fetching your Todoist tasks…"; renderTodos();
  setTimeout(() => { if (!answered) { S.todoNote = "Todoist hasn't answered yet. If this stays, reload the page. (Detail: no reply)"; renderTodos(); } }, 15000);
  const merge = () => {
    const seen = new Set(), out = [];
    Object.keys(sets).forEach(k => sets[k].forEach(t => { if (!seen.has(t.id)) { seen.add(t.id); out.push(t); } }));
    S.todos = out; S.todoNote = ""; renderTodos();
  };
  // projectName: the Todoist project's own name, used when a task carries no project label.
  const watch = (key, inp, projectName) => mcp.watchTool(server, "find-tasks", inp, ev => {
    answered = true;
    if (ev.type === "error") {
      const c = ev.error && ev.error.code;
      if (["needs_reauth", "server_not_connected", "blocked_by_policy", "approval_required", "not_in_manifest"].includes(c)) { Object.keys(sets).forEach(k => { sets[k] = []; }); S.todos = []; }
      S.todoNote = mcpMessage(ev.error); renderTodos(); return;
    }
    const p = ev.result && ev.result.payload;
    const tasks = p && Array.isArray(p.tasks) ? p.tasks : [];
    sets[key] = tasks.map(t => { const labels = Array.isArray(t.labels) ? t.labels : []; return {
      id: String(t.id), title: t.content, project: labels.find(l => !people.includes(l)) || projectName || "", who: labels.find(l => people.includes(l)) || "",
      from: "", dueIn: t.dueDate ? dayDiff(String(t.dueDate).slice(0, 10)) : null, done: false }; });
    // The Desk shows only what is overdue or due through the coming Sunday.
    sets[key] = sets[key].filter(t => t.dueIn !== null && t.dueIn <= weekEnd());
    merge();
  }, { refetchInterval: 120000 });
  todoistWatch = watch("carson", input, "");
  // Projects the user chose in setup, each read on its own.
  if (S.meta.todoist_show === "chosen" && Array.isArray(S.meta.todoist_projects)) {
    S.meta.todoist_projects.slice(0, 20).forEach(pr => {
      const id = String((pr && pr.id) || "");
      if (id && id !== input.projectId) watch("p:" + id, { projectId: id, limit: 100 }, String(pr.name || ""));
    });
  }
  // "Everything in my Todoist": whatever is overdue or due through the coming Sunday, from any project.
  if (S.meta.todoist_show === "all") watch("all", { filter: "overdue | 7 days", limit: 100 });
}

async function tick(id, checked) {
  const app = S.meta && S.meta.todo_app;
  const t = S.todos.find(x => x.id === id) || S.all.find(x => x.id === id);
  if (!t) return;
  if (app === "todoist") {
    if (!checked) { renderTodos(); return; }
    t.done = true; renderTodos();
    try {
      await mcp.callTool(S.meta.todoist_server || "Todoist", "complete-tasks", { ids: [id] });
      try { await mcp.invalidate(S.meta.todoist_server || "Todoist", "find-tasks"); } catch (e) {}
    } catch (e) { t.done = false; S.todoNote = ""; renderTodos(); el("todo-hint").textContent = "That one couldn't be marked done in Todoist. " + mcpMessage(e); }
    return;
  }
  try {
    await db.doc("todos/" + id).update(checked ? { status: "done", done_at: todayIso(), changed_at: stamp() } : { status: "open", done_at: "", changed_at: stamp() });
  } catch (e) { el("todo-hint").textContent = "That change couldn't be saved. Please try again in a moment."; renderTodos(); renderAll(); }
}

async function answer(id, a) {
  const w = S.waiting.find(x => x.id === id);
  if (!w || w.answer) return;
  const patch = { answer: a, answered_at: new Date().toISOString() };
  try {
    if (a === "yes" && w.kind !== "event" && S.meta && S.meta.todo_app === "list" && w.todo && w.todo.title) {
      await db.doc("todos/from-" + id).set(Object.assign({ status: "open", done_at: "" }, w.todo));
      patch.added = true;
    }
    await db.doc("waiting/" + id).update(patch);
  } catch (e) { el("wait-count").textContent = "couldn't save that answer; please try again"; }
}

el("f-project").addEventListener("change", renderTodos);
el("f-who").addEventListener("change", renderTodos);
el("todos").addEventListener("change", e => { const id = e.target && e.target.dataset && e.target.dataset.id; if (id) tick(id, e.target.checked); });
el("goals").addEventListener("click", e => { const b = e.target.closest("button[data-goal]"); if (b) tapGoal(b.dataset.goal, b.dataset.on === "1"); });
el("tabs").addEventListener("click", e => { const b = e.target.closest("button[data-view]"); if (b) showView(b.dataset.view); });
el("book-add").addEventListener("submit", e => { e.preventDefault(); addDate(e.target); });
el("book-list").addEventListener("submit", e => { e.preventDefault(); const f = e.target.closest("form[data-form]"); if (f) saveDate(f.dataset.form, f); });
el("book-list").addEventListener("click", e => {
  const ed = e.target.closest("button[data-edit]");
  if (ed) { S.dEditing = ed.dataset.edit; S.dRemoving = ""; renderBook(true); const f = el("de-title"); if (f) f.focus(); return; }
  const b = e.target.closest("button[data-do]"); if (!b) return;
  const f = b.closest("form[data-form]"); const id = f && f.dataset.form; if (!id) return;
  if (b.dataset.do === "cancel") { S.dEditing = ""; S.dRemoving = ""; renderBook(true); }
  else if (b.dataset.do === "remove") { S.dRemoving = id; renderBook(true); }
  else if (b.dataset.do === "remove-no") { S.dRemoving = ""; renderBook(true); }
  else if (b.dataset.do === "remove-yes") { b.disabled = true; removeDate(id); }
});
el("a-project").addEventListener("change", () => renderAll());
el("a-who").addEventListener("change", () => renderAll());
el("add-form").addEventListener("submit", e => { e.preventDefault(); addTodo(e.target); });
el("all-list").addEventListener("change", e => { const id = e.target && e.target.type === "checkbox" && e.target.dataset.id; if (id) tick(id, e.target.checked); });
el("all-list").addEventListener("submit", e => { e.preventDefault(); const f = e.target.closest("form[data-form]"); if (f) saveTodo(f.dataset.form, f); });
el("all-list").addEventListener("click", e => {
  const ed = e.target.closest("button[data-edit]");
  if (ed) { S.editing = ed.dataset.edit; S.removing = ""; renderAll(true); const f = el("e-title"); if (f) f.focus(); return; }
  const b = e.target.closest("button[data-do]"); if (!b) return;
  const f = b.closest("form[data-form]"); const id = f && f.dataset.form; if (!id) return;
  if (b.dataset.do === "cancel") { S.editing = ""; S.removing = ""; renderAll(true); }
  else if (b.dataset.do === "remove") { S.removing = id; renderAll(true); }
  else if (b.dataset.do === "remove-no") { S.removing = ""; renderAll(true); }
  else if (b.dataset.do === "remove-yes") { b.disabled = true; removeTodo(id); }
});
el("waiting").addEventListener("click", e => { const b = e.target.closest("button[data-a]"); if (b) { b.disabled = true; answer(b.dataset.id, b.dataset.a); } });
el("today").textContent = new Date().toLocaleDateString(undefined, { weekday: "long", month: "long", day: "numeric" });

(async () => {
  try { db = await window.claude.use("db"); } catch (e) { db = null; }
  if (!db) { el("summary").textContent = "Your desk can't be opened here. Open this page inside Claude while signed in."; return; }
  const slow = setTimeout(() => { if (!S.ready) el("summary").textContent = "Still fetching your desk. If this stays, check your connection."; }, 10000);
  const fail = () => { clearTimeout(slow); if (!S.ready) el("summary").textContent = "Your desk can't be reached right now. Please try again later."; };
  let listSub = null, bookSub = null, goalSub = null;

  db.doc("desk/meta").onSnapshot(async snap => {
    clearTimeout(slow);
    if (!snap.exists) { S.ready = false; el("summary").textContent = "Carson hasn't filled in your desk yet. Tell Carson: refresh my desk."; return; }
    S.meta = snap.data(); S.ready = true; renderMeta();
    const liveCal = liveCalendar();
    let why = null;
    if (!mcp && (S.meta.todo_app === "todoist" || liveCal)) { try { mcp = await window.claude.use("mcp"); } catch (e) { mcp = null; why = e; } }
    if (liveCal && mcp) { try { startCalendar(); } catch (e) {} }
    if (S.meta.todo_app === "todoist") {
      if (mcp) { try { startTodoist(); } catch (e) { S.todoNote = "Your Todoist tasks can't be shown in this view." + detail(e); } try { watchGoalTasks(); } catch (e) {} }
      else { S.todoNote = "Your Todoist tasks can't be shown in this view." + (detail(why) || " (Detail: connectors unavailable)"); }
    } else if (S.meta.todo_app === "list" && !listSub) {
      listSub = db.collection("todos").onSnapshot(useListTodos, fail);
    }
    if (S.meta.calendar_app === "datebook" && !bookSub) bookSub = db.collection("book").onSnapshot(useBook, () => {});
    if (wants("goals") && !goalSub) {
      goalSub = true;
      db.collection("goals").onSnapshot(snap => { S.goals = snap.docs.map(d => Object.assign({ id: d.id }, d.data() || {})); renderGoals(); try { watchGoalTasks(); } catch (e) {} }, () => {});
      db.collection("goal_log").onSnapshot(snap => { S.goalLog = snap.docs.map(d => Object.assign({ id: d.id }, d.data() || {})); renderGoals(); }, () => {});
    }
    renderTabs(); renderSections();
    renderTodos(); renderEvents(); renderBook(); renderGoals();
  }, fail);

  const sub = (name, key, render) => db.collection(name).onSnapshot(snap => {
    S[key] = snap.docs.map(d => Object.assign({ id: d.id }, d.data() || {})); render();
  }, () => {});
  sub("events", "events", renderEvents);
  sub("dates", "dates", renderDates);
  sub("filed", "filed", renderFiled);
  sub("waiting", "waiting", renderWaiting);
})();
</script>
</body>
</html>
```
