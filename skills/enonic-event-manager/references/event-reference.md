# Event Reference

## Event API (lib-event)

### Dependency

Add to `build.gradle`:

```groovy
dependencies {
  include "com.enonic.xp:lib-event:${xpVersion}"
}
```

Import in controller:

```typescript
import eventLib from '/lib/xp/event';
```

### listener(params)

Creates an event listener.

**Parameters:**

| Key        | Type     | Description                                                              |
|------------|----------|--------------------------------------------------------------------------|
| type       | string   | Pattern: `.` is literal, `*` matches any sequence. Example: `node.*`     |
| callback   | function | Function receiving the event object                                      |
| localOnly  | boolean  | If `true`, only local events; default `false`                            |

**Returns:** `void`

**Example:**

```typescript
eventLib.listener({
  type: 'node.*',
  localOnly: false,
  callback: (event) => {
    log.info('event: %s', JSON.stringify(event));
  }
});
```

### send(params)

Sends a custom event (prefixed with `custom.`).

**Parameters:**

| Key         | Type    | Description                              |
|-------------|---------|------------------------------------------|
| type        | string  | Event type (auto-prefixed `custom.`)     |
| distributed | boolean | `true` to distribute across cluster      |
| data        | object  | Additional event payload                 |

**Example:**

```typescript
eventLib.send({
  type: 'myEvent',
  distributed: false,
  data: { a: 1, b: 2 }
});
```

## Node Event Types

Node events are emitted when repository nodes (including content) change.

| Event Type      | Description                                      |
|-----------------|--------------------------------------------------|
| node.created    | A node was created                               |
| node.updated    | A node was updated                               |
| node.deleted    | A node was deleted                               |
| node.pushed     | A node was pushed (published) to another branch   |
| node.duplicated | A node was duplicated                            |
| node.moved      | A node was moved or renamed                      |
| node.sorted     | A node's children sort order changed             |
| node.stateUpdated | A node's state was updated                     |

### Event Object Structure

> In the `repo` field below, `com.enonic.cms.myproject` illustrates the `com.enonic.cms.<project-name>` repository-ID pattern; the actual value reflects the content project that emitted the event. The legacy `com.enonic.cms.default` repository is deprecated and hidden unless enabled via configuration.

```json
{
  "type": "node.pushed",
  "timestamp": 1490091051699,
  "localOrigin": true,
  "distributed": true,
  "data": {
    "nodes": [
      {
        "id": "e1f57280-d672-4cd8-b674-98e26e5b69ae",
        "path": "/content/mysite/blog/my-post",
        "branch": "master",
        "repo": "com.enonic.cms.myproject"
      }
    ]
  }
}
```

Additional properties appear on specific event types:
- **`node.moved`**: Each node entry includes `newPath` (string) — the destination path after the move or rename.
- **`node.stateUpdated`**: The `data` object includes `state` (string) — the new state value.

### Path Filtering

Filter events by inspecting `event.data.nodes[].path`:

```typescript
eventLib.listener({
  type: 'node.pushed',
  callback: (event) => {
    const nodes = event.data.nodes || [];
    const blogNodes = nodes.filter(n => n.path.startsWith('/content/mysite/blog'));
    if (blogNodes.length > 0) {
      // process only blog content
    }
  }
});
```

### Branch Filtering

Filter by branch when only master (published) or draft events matter:

```typescript
const masterNodes = nodes.filter(n => n.branch === 'master');
```

## Task API (lib-task)

### Dependency

```groovy
dependencies {
  include "com.enonic.xp:lib-task:${xpVersion}"
}
```

Import:

```typescript
import taskLib from '/lib/xp/task';
```

### executeFunction(params)

Executes a function asynchronously in the background.

**Parameters:** Object with `description` (string) and `func` (function).

**Returns:** `string` — Task ID.

```typescript
const taskId = taskLib.executeFunction({
  description: 'CDN cache invalidation',
  func: () => {
    taskLib.progress({ info: 'Starting invalidation' });
    invalidateCdnPaths(paths);
    taskLib.progress({ info: 'Completed' });
  }
});
```

### submitTask(params)

Submits a named task (defined by a task descriptor XML and controller) for asynchronous execution.

**Parameters:** Object with `descriptor` (string — task name relative to the current application, or fully qualified `<appKey>:<taskName>`), `name` (optional string — task name shown in task info; defaults to the descriptor name), `config` (optional object — must be valid against the `form` schema in the task descriptor).

**Returns:** `string` — Task ID.

```typescript
const taskId = taskLib.submitTask({
  descriptor: 'com.example.myapp:sync-content',
  config: {
    sourceUrl: 'https://api.example.com/content',
    batchSize: '100'
  }
});
```

`submit` and `submitNamed` are deprecated since XP 7.7.0; use `executeFunction` and `submitTask` instead.

### Named Task Structure

Named tasks are defined by a descriptor and a controller placed in `src/main/resources/tasks/<taskName>/`:

- **Descriptor:** `<taskName>.xml` — defines the task description and an optional parameter form schema.

```xml
<task>
  <description>Background job</description>
  <form>
    <input type="Long" name="count">
      <label>Number of items to process</label>
      <occurrences minimum="1" maximum="1"/>
    </input>
  </form>
</task>
```

- **Controller:** `<taskName>.js` (or `.ts`) — exports a `run` function. Since XP 7.13.0, `taskId` is provided as a second argument.

```typescript
exports.run = function (params, taskId) {
  taskLib.progress({ info: 'Initializing task ' + taskId });
  // processing logic
  taskLib.progress({ info: 'Task completed ' + taskId });
};
```

**Distributable tasks (XP 7.6.0+):** Named tasks can be distributed across cluster nodes. Only one node executes the task. Configure `com.enonic.xp.task.cfg` to control which nodes accept distributable tasks. Distributable tasks execute with the same context (user, repository/branch) they were originally submitted in.

### progress(params)

Reports progress from inside a running task. Throws an exception if called outside a task, such as directly in an event listener or service controller.

**Parameters:** Object with `info` (string), `current` (number), `total` (number).

### list(params?)

Returns running tasks (an aggregated list on clustered environments). Optional filter by `name` (string pattern) and `state` (`WAITING`, `RUNNING`, `FINISHED`, `FAILED`).

### get(taskId)

Returns the current state and progress details for the specified task.

**Parameters:** `taskId` (string).

**Returns:** `TaskInfo` object or `null` if the task was not found.

### isRunning(task)

Checks if any task with the given name or id is currently running.

**Parameters:** `task` (string — name or id).

**Returns:** `boolean` — `true` if a task with the specified name or id has state `RUNNING`.

### sleep(timeMillis)

Causes the current execution thread to sleep for the specified number of milliseconds. Only works inside a task. Useful for throttling or polling in long-running tasks.

**Parameters:** `timeMillis` (number).

### Task Events

| Event Type     | Description         |
|----------------|---------------------|
| task.submitted | Task was submitted  |
| task.updated   | Task was updated    |
| task.removed   | Task was removed    |
| task.finished  | Task completed      |
| task.failed    | Task failed         |

## Application Lifecycle Events

Events emitted when applications start or stop:

| Event Type             | Description                    |
|------------------------|--------------------------------|
| application.started    | An application was started     |
| application.stopped    | An application was stopped     |
| application.installed  | An application was installed   |
| application.uninstalled| An application was uninstalled |

## Event use cases

Common patterns for events in Enonic XP:
- **Cache invalidation:** Listen for `node.pushed` to purge CDN or local caches.
- **Notifications:** Combine with websockets to push real-time updates to connected clients.
- **Job triggering:** Kick off reindexing, report generation, or external sync on content changes.
