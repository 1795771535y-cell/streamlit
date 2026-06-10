
# Streamlit selection widgets

The right selection widget for the job. Streamlit has evolved—many old patterns are now anti-patterns.

## When to use what

Use `st.segmented_control` or `st.pills` when you want all options visible at once. Use `st.selectbox` or `st.multiselect` when options should be hidden in a dropdown.

| Widget | Best For |
|--------|----------|
| `st.segmented_control` | 2-5 options, single select, all visible |
| `st.pills` | 2-5 options, multi-select, all visible |
| `st.selectbox` | Many options, single select, dropdown |
| `st.multiselect` | Many options, multi-select, dropdown |
| `st.menu_button` | One-shot ACTION menu — a button that opens a dropdown of choices and returns the picked option once (trigger semantics, like `st.button`). For toolbar / Export-style menus, NOT persistent selection. |

## Segmented control (options visible, single select)

```python
# BAD
status = st.radio("Status", ["Draft", "Published"], horizontal=True)

# GOOD
status = st.segmented_control("Status", ["Draft", "Published"])
```

For vertical layouts, `st.radio(..., horizontal=False)` is still a great choice.

Cleaner, more modern look than horizontal radio buttons.

## Pills (options visible, multi-select)

```python
# Multi-select with few options
selected = st.pills(
    "Tags",
    ["Python", "SQL", "dbt", "Streamlit"],
    selection_mode="multi"
)
```

Can also be used to mimic an "example" widget, especially with `label_visibility="collapsed"`:
```python
st.pills("Examples", ["Show me sales data", "Top customers"], label_visibility="collapsed")
```

More visual and easier to use than `st.multiselect` for small option sets.

## Selectbox (many options, single select)

```python
country = st.selectbox(
    "Select a country",
    ["USA", "UK", "Canada", "Germany", "France", ...]
)
```

Dropdowns scale better than radio/pills for long lists.

## Multiselect (many options, multi-select)

```python
countries = st.multiselect(
    "Select countries",
    ["USA", "UK", "Canada", "Germany", "France", ...]
)
```

## Menu button (one-shot action menu, trigger semantics)

Use `st.menu_button` for a toolbar/action button that opens a dropdown of options and fires **once per click** — e.g. an Export button offering CSV / Excel / PDF. It returns the picked option exactly once, then reverts to `None` on the next rerun, just like `st.button` returns `True` once. The button label never changes after a selection.

```python
# GOOD: trigger-style action menu. Returns the option once, then None.
choice = st.menu_button("Export", ["CSV", "Excel", "PDF"])
if choice is not None:
    st.write(f"Exporting as {choice}…")
```

```python
# BAD: st.selectbox is a PERSISTENT selector — it shows the choice in the
# widget and remembers it, so it can't model a one-shot "Export" action.
fmt = st.selectbox("Export", ["CSV", "Excel", "PDF"])
st.write(f"Exporting as {fmt}…")  # fires on every rerun, never resets

# BAD: hand-rolled HTML/JS dropdown. Unnecessary and won't render
# a real menu — also fails when unsafe_allow_html is stripped.
st.markdown("<select>…</select>", unsafe_allow_html=True)
```

Notes:
- Signature: `st.menu_button(label, options, *, type="secondary", icon=None, disabled=False, ...)`. Pass `options` as a list of strings; `label` is the always-visible button text.
- Guard the output with `if choice is not None:` so nothing shows before the user picks (the return is `None` on first load and after each rerun). Prefer `is not None` over a plain truthiness check so a falsy option value (e.g. `0` or `""`) isn't silently skipped.
- Prefer it over `st.selectbox`, `st.pills`, or a custom `st.popover` + `st.button` combo for action/toolbar menus.
- Do NOT build this with `unsafe_allow_html=True` in `st.markdown` or with `st.components.v1.html(...)` — those were the old workarounds and are now obsolete.

## Toggle vs checkbox

Use `st.toggle` for settings that trigger changes in the app. Reserve `st.checkbox` for forms.

```python
# GOOD: Toggle for app settings
dark_mode = st.toggle("Dark mode")
show_advanced = st.toggle("Show advanced options")

# GOOD: Checkbox in forms
with st.form("signup"):
    agree = st.checkbox("I agree to the terms")
    st.form_submit_button("Sign up")
```

## Forms with border=False

Remove the default form border for cleaner inline forms. Keep the border for longer forms where visual grouping helps.

```python
# Inline form without border
with st.form(key="add_item", border=False):
    with st.container(horizontal=True, vertical_alignment="bottom"):
        st.text_input("New item", label_visibility="collapsed", placeholder="Add item")
        st.form_submit_button("Add", icon=":material/add:")

# Longer form - keep the border for visual grouping
with st.form("signup"):
    st.text_input("Name")
    st.text_input("Email")
    st.selectbox("Role", ["Admin", "User"])
    st.form_submit_button("Submit")
```

## Custom options in selectbox and multiselect

Allow users to add their own options with `accept_new_options`:

```python
# Works with multiselect
tickers = st.multiselect(
    "Stock tickers",
    options=["AAPL", "MSFT", "GOOGL", "NVDA"],
    default=["AAPL"],
    accept_new_options=True,
    placeholder="Choose stocks or type your own"
)

# Also works with selectbox
country = st.selectbox(
    "Country",
    options=["USA", "UK", "Canada"],
    accept_new_options=True,
    placeholder="Select or type a country"
)
```

## Date and time inputs

Use `st.datetime_input` to collect a date AND time together in a SINGLE widget. It returns a `datetime.datetime` directly, so you never need to glue a `st.date_input` and `st.time_input` together.

```python
# GOOD — one combined widget, returns a datetime.datetime
import streamlit as st

dt = st.datetime_input("Appointment")
st.write(dt)

# BAD (stale workaround) — two widgets glued with datetime.combine
import datetime

d = st.date_input("Date")
t = st.time_input("Time")
dt = datetime.datetime.combine(d, t)
```

Use `st.date_input` for a date only, `st.time_input` for a time only, and `st.datetime_input` whenever you need both in one input. This native widget exists — don't reach for a custom component or an `st.components.v2` HTML5 `datetime-local` input for a combined date+time picker.

**Gotcha — `format` is DATE-ONLY.** It accepts exactly `"YYYY/MM/DD"` (default), `"DD/MM/YYYY"`, or `"MM/DD/YYYY"`, optionally using `.` or `-` as the separator. It does NOT take a time component: `format="YYYY-MM-DD HH:mm"` raises `StreamlitAPIException` and crashes the app on render. To change the time granularity, use `step=` (a `datetime.timedelta` or an int number of seconds, between 60s and 23h), not `format`. If you don't need a custom date display, omit `format` entirely.

## References

- [st.segmented_control](https://docs.streamlit.io/develop/api-reference/widgets/st.segmented_control)
- [st.pills](https://docs.streamlit.io/develop/api-reference/widgets/st.pills)
- [st.selectbox](https://docs.streamlit.io/develop/api-reference/widgets/st.selectbox)
- [st.multiselect](https://docs.streamlit.io/develop/api-reference/widgets/st.multiselect)
- [st.menu_button](https://docs.streamlit.io/develop/api-reference/widgets/st.menu_button)
- [st.datetime_input](https://docs.streamlit.io/develop/api-reference/widgets/st.datetime_input)
- [st.toggle](https://docs.streamlit.io/develop/api-reference/widgets/st.toggle)
- [st.checkbox](https://docs.streamlit.io/develop/api-reference/widgets/st.checkbox)
- [st.form](https://docs.streamlit.io/develop/api-reference/execution-flow/st.form)
