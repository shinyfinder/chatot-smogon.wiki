## Usage
*Availability: Select Guilds*

`/raters [format] [user] [broadcast]`

* `format` (Optional): Tier which the user raters teams for (i.e. OU, UU, NatDex, etc)
* `user` (Optional): Username (or id) of the rater
* `broadcast` (Optional): Whether to make the output public. Default: false.


**Example**:
```
/raters format:ou
```

## Permissions
* **Chatot**: None
* **Users**: None

## Description

*Summary: Lists the registered team raters.*

If a `format` is provided, all of the raters for that `format` are listed. Providing a `user` lists the formats they rate for. If a user provides both a `format` and a `user`, Chatot will confirm whether they rate for that format. All responses are ephemeral unless you pass `True` to the `broadcast` option.