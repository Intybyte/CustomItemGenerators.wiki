You can add certain conditions to always be true in order for a specific machine to work, I call these conditions Validators.

<hr>

`time-range: 1000-2000`

Default is unset, what this does is allowing the machine to tick only during a time set, you must specify it using either numbers or the the corresponding minecraft keyword, here are the list:

```kts
"day" -> 1000
"noon" -> 6000
"night" -> 13000
"midnight" -> 18000
```

So you can also specify stuff like `time-range: day-5000` and vice versa, or use both keywords

<hr>

`requires-sky-access: false`

Defaults to false, if true the machine won't work if it has a block that blocks its sky access, even if it is 200 blocks up, it still won't work, it must have DIRECT sky access.