# Configuration

ICU can be configured in the `config.json` file. 

## General Configuration

* **screen_full** (true, false) - full screen ICU window (ignores screen_height/screen_width options). Default: false
* **screen_height** (int) - height of ICU window. Default: 800
* **screen_width** (int) - width of the ICU window. Default: 800
* **screen_x** (int) - x position of the ICU window. Default: 0
* **screen_y** (int) - y position of the ICU window. Default: 0
}

## Event Configuration
Internal ICU events can be triggered according to schedules defined in the configuration. There are four kinds of schedules that can be specified, single, multi, repeating, and custom. Schedules are specified in the `"schedule`" section of the `config.json` file, for example:
```
{ 
   "schedule": {
      "scale_0": 1000,
      "scale_1": 1500,
      "scale_2": 2000,
      "scale_3": 2500
   }
}

```
### Single-Event Schedule

A single event schedule is specified simple as an integer, `"scale_0" : 1000` will cause an event to happen 1000ms after ICU begins.

```
t: 0 ------ 1000 ------ 2000 ------ 3000 ---
e: ---------- | ---------------------------- 
```

### Multi-Event Schedule

Multiple events can be schedules using a list of integer values, specified with square brackets `[ ]`, `"scale_0" : [1000, 2000]` will trigger an event at 1000ms then wait 2000ms before triggering a second event.

```
t: 0 ------ 1000 ------ 2000 ------ 3000 ---
e: ---------- | --------------------- | ---- 
```

### Repeating-Event Schedule

Events schedules can be repeated by enclosing a list in a second pair of square brackets, `"scale_0" : [[500, 1000]]`.

```
t: 0 ------- 1000 ------- 2000 ------- 3000 ---
e: ---- | ---------- | ---- | ---------- | ---- 
```

### Custom-Event Schedule

More complex schedules can be specified programmatically by subclassing `icu.config.Distribution`, subclasses will automatically be registered with the config module. Custom schedule are specified in `config.json` as `<name>(<arg1>, <arg2>, ...,<argn>)` where `<name>` is the class name and `<argi>` is an argument for the `__init__` method. Arguments should be parsed by the class. The method `sample(self) -> int` should be defined, which when called returns the time to wait before triggering the next event. 

Some common distributions have been defined for convenience.

#### Uniform Distribution
Takes the form `uniform(a,b)` where `a` and `b` are the lower and upper bounds (int > 0) of the domain, `"schedule_scale" : uniform(0, 1000)`, will trigger an event at random intervals but wait no longer than 1000ms. 

#### Normal Distribution
Takes the form `normal(mu, sigma)` where `mu` and `sigma` are the mean and standard deviation of a Gaussian distribution, `"schedule_scale" : normal(1000,100)`, will trigger events at random intervals centered around 1000ms. Note that negative sample values are treated at 0 (i.e. immediately trigger and event).

# Widgets
* `schedule_scale`
* `schedule_tracking`
* `schedule_warning_light`





