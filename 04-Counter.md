# Tutorial: counter

The smallest useful live component: one number, two buttons, reactive updates.

This tutorial assumes you completed [[03 Boot Sequence|Boot sequence]] or
already load the engine and call `Jslade.start()`.

---

## Component: `demo/counter.jsd`

```html
<noembed name="demo/counter">
<script>
props({ count: 0 })

function increment() {
    this.count++
}

function decrement() {
    this.count--
}
</script>

<style scoped>
.counter {
    display: inline-flex;
    gap: 0.5rem;
    align-items: center;
    font-family: system-ui, sans-serif;
}
.counter button {
    width: 2rem;
    height: 2rem;
    cursor: pointer;
}
.count {
    min-width: 2rem;
    text-align: center;
    font-weight: 600;
}
</style>

<template>
<div style-scoped class="counter">
    <button type="button" @click(this.decrement())">−</button>
    <span class="count">{{ count }}</span>
    <button type="button" @click(this.increment())">+</button>
</div>
</template>
</noembed>
```

---

## Page snippet

```html
<jslade name="demo/counter" props='{ "count": 0 }'></jslade>

<script src="/assets/js/jslade.min.js"></script>
<script>
    Jslade.import({ 'demo/counter': '…full .jsd text…' })
    Jslade.start()
</script>
```

Click **+** or **−**. `this.count++` writes to reactive state; the template re-runs; the span
updates in place.

---

## What you just used

| Piece | Role |
|-------|------|
| `props({ count: 0 })` | Default state merged with `props='…'` on the placeholder |
| `function increment()` | Template-callable method — must use `function`, not arrow at top level |
| `@click(this.increment())` | CSP-safe event binding |
| `{{ count }}` | Escaped output |
| `style-scoped` + `<style scoped>` | Component-local CSS |

---

## 💡 Debug moment

1. Add the [[21 Setup And Workflow|debug bar]] and call `attachDebug(Jslade)` after `start()`.
2. Press `Ctrl + \` → tab **Components**.
3. You should see one instance (`demo/counter`). Click ℹ → edit **State** JSON to `{ "count": 42 }` → **Apply** — the DOM updates without reload.

Next: [[05 Task List|Task list]] — conditionals, loops, and form input.


---

← [[03 Boot Sequence|Boot sequence]] · [[05 Task List|Tutorial: task list]] →
