<!--<capability id="valdr.core.tools.pm-compose" pack="valdr" role="integration">-->
# Combine PM reads with pm_compose

Use `pm_compose` when several reads can answer one question. Return the totals, keys or exceptions the user needs. For a single lookup, use the direct PM tool. Use the appropriate PM tool for changes to records.

<!--<instructions>-->

## Discover what this connection allows

Use the connected Valdr tool names. The examples use the `mcp__valdr__` prefix.

```text
mcp__valdr__pm_compose { "action": "help" }
mcp__valdr__pm_compose { "action": "search", "params": { "kind": "actions" } }
mcp__valdr__pm_compose { "action": "search", "params": { "kind": "actions", "tool": "pm_task", "readAction": "search" } }
```

- Check `actions`, `helpers`, `limits` and `cautions` in help. If Compose is absent, use permitted direct tools.
- Read `matches`. Pass each non-null `nextAfter` as `params.after` with the same search until `nextAfter` is null. Only use reads available to this caller.
- For each unfamiliar read, look up `tool` and `readAction` together. Check `paramsSchema`, `resultFields`, and the sample and paging details when present. A direct PM action may accept different fields.

## Run a report

Pass one async JavaScript function as a string in `params.source` and data as an object in `params.input`. Use short tool names inside the function. Await each operation before starting the next. Return compact JSON.

For this example, look up `pm_project.list` with `search`. Check that `paramsSchema` accepts `limit` and `cursor`, and that `resultFields` includes `projects` and `nextCursor`.

```text
mcp__valdr__pm_compose {
  "action": "execute",
  "params": {
    "source": "async input => { const page = await valdr.call('pm_project', 'list', input); return {keys: page.projects.map(p => p.key), nextCursor: page.nextCursor} }",
    "input": { "limit": 8 }
  }
}
```

Read `value` for the answer and `calls` for the reads performed. A non-null `value.nextCursor` means more projects remain. Set `input.cursor` to that value for the next run.

### Count tasks in review by project

Check that `pm_task.search` lists `total` in `resultFields`. If both reads are available and help lists `pages` and `batch`, use this function as `source` with `input: {}`. It reads up to eight projects and uses each search's `total` to count all matches even though it requests only one task. If a count is missing, report it as unknown.

```js
async (input) => {
  for await (const page of valdr.pages("pm_project", "list", {}, {
    limit: 8, maxPages: 1, resume: input.resume
  })) {
    const requests = page.items.map(({ key }) => ({
      tool: "pm_task", action: "search",
      params: { projectKey: key, status: "in_review", limit: 1 }
    }))
    const answers = requests.length ? await valdr.batch(requests) : []
    const rows = page.items.map(({ key }, i) => ({ key, count: answers[i].total }))
    return { rows, complete: page.next === null, next: page.next }
  }
}
```

- Each page and each batch item costs one read. The example uses at most nine reads. Use `maxPages` to bound a scan and keep paging options separate from filters. Batch only independent reads, in groups of one to eight. Results follow request order.
- If the helpers are absent, use sequential `await valdr.call(tool, action, params)` calls within the limits in help. Follow each read's own paging fields.
- Append `value.rows` only after a successful page. If `value.complete` is false, pass `value.next` unchanged as `input.resume` with the same filters. Stop when `next` is null. Omitting `resume` or setting it to null starts over.
- Report partial coverage if you stop early. Pages read live data. If the data changes during the scan and the results disagree, restart the report.

## Save and reuse a script

Save only when the user wants a reusable script, help lists `save`, and the successful inline run returned an `executionId`. Use the same connection and session. Keep sensitive values out of saved source, names and descriptions. Pass changing values through `input`.

```text
mcp__valdr__pm_compose { "action": "save", "params": { "executionId": "<from the report run>", "name": "Review counts", "description": "Count tasks in review per project. Start with {}. Pass value.next as input.resume for the next page. Stop when value.next is null." } }
mcp__valdr__pm_compose { "action": "search", "params": { "kind": "scripts", "query": "Review counts" } }
mcp__valdr__pm_compose { "action": "search", "params": { "kind": "scripts", "scriptId": "<scriptId>", "revision": "<revision>" } }
mcp__valdr__pm_compose { "action": "execute", "params": { "scriptId": "<scriptId>", "revision": "<revision>", "input": {} } }
```

Use the exact `scriptId` and `revision` from the save or search result. Inspect the saved source before reuse. Supply fresh input and omit `source` when running a revision. Each run uses current data and permissions.

## Recover from a failed run

Check `isError`, the message, `calls` and any `diagnostic`. Discard the failed page and retry from its incoming position after correcting the problem.

- For invalid parameters, check the exact read schema. For denied or unavailable reads, check discovery again and explain any missing access.
- If a page or result is too large, reduce the page size or return fewer fields. If the run reaches its time or read limit, do less work per run.
- If the server is busy, wait before retrying. If an execution ID is unavailable, run the source again before saving.

<!--</instructions>-->
<!--</capability>-->
