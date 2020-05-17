# Configuration

ICU can be configured in the `config.json` file. 

## General Configuration

* **screen_full** (true, false) - full screen ICU window (ignores screen_height/screen_width options). Default: false
* **screen_height** (int) - height of ICU window. Default: 800
* **screen_width** (int) - width of the ICU window. Default: 800
* **screen_x** (int) - x position of the ICU window. Default: 0
* **screen_y** - y position of the ICU window. Default: 0
}

## Event Configuration
Internal ICU events can be triggered according to schedules defined in the configuration. There are four kinds of schedules that can be specified, single, multi, repeating, and custom.

### Single-Event Schedule

A single event schedule is specified simple as an integer, `"schedule_scale" : 1000` will cause a `scale` event to happen at 1000ms after ICU begins.

### Multi-Event Schedule

Multiple events can be schedules using a list of integer values, specified with square brackets `[ ]`, `"schedule_scale" : [1000, 2000]` will trigger an event at 1000ms then wait 2000ms before triggering a second event.

```
t: 0 ------ 1000 ------ 2000 ------ 3000 ---
e: ---------- | --------------------- | ---- 
```

### Repeating-Event Schedule

Events schedules can be repeated by enclosing a list in a second pair of square brackets, "`"schedule_scale" : [[500, 1000]]`

```
t: 0 ------ 1000 ------ 2000 ------ 3000 ---
e: ---------- | --------------------- | ---- 
```
### Custom-Event Schedule





