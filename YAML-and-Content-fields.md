[YAML](https://yaml.org/) was chosen as main markup language for this project.

Here is a quick start:

```yaml
# Any line that starts with "#" is a comment

# Most of the documents have "name" or "title" as the first field:
name: The Matrix
# here "name" is the "key" and "The Matrix" is the "value".

# Because colon ":" is a special character in YAML,
# if value contains it, then it should be wrapped in double quotes:
name: "Glass Onion: A Knives Out Mystery"

# Multiple-line strings can be written as "folded blocks" (newlines are ignored):
description: >
  A computer hacker learns from mysterious rebels about the true nature
  of his reality and his role in the war against its controllers.

# Some fields can be list of values. 
genres:
  - action
  - sci-fi
  - thriller

# Due to some custom logic in this project,
# some special fields accept either a single value or a list of values:
producers: Joel Silver
# In other file the same field could be the list:
producers:
  - Ram Bergman
  - Rian Johnson

# `length` field represents a time duration –
# sequence of decimal numbers, each with optional fraction, e.g.:
length: 136m
# Alternatively, same value could be presented as "2h16m"
```
