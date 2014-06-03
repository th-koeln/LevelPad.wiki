Could be used for the frontend routes as well as the `/API` rest calls...

| Route | Description |
|---|---|
| `/users/:username` | |
| `/:module` | `:module` is a slug for the module short name |
| `.../:subject` | ... and `:subject` is a slug for the subject semester and year |
| `....../tasks/:task` | ... and `:task` is a continuously number (for this subject) |
| `....../teams/:team` | ... and `:team` is a continuously number (for this subject) |
| `....../users/:username` | Use this for example for an people overview |
| `....../users/students/:username` | Use this to add a new student (`POST user to .../students`) |
| `....../users/assistants/:username` |  |
