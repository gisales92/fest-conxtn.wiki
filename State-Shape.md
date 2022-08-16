# Slices of State

## Overall Shape

```
state: {
      ui: {},
      session: {},
      events: {},
      genres: {},
      user: {},
      posts: {},
      replies: {},
}
```

## UI Slice of State

```
ui: {
      modal: <value>
}
```

## Session Slice of State

```
session: {
      user: {}
}
```

## Events Slice of State

```
events: {
      all: {},
      genre: {},
      current: {},
      user: {},
}
```

## Genres Slice of State

```
genres: {
      all: {},
      current: {},
      user: {},
}
```

## User Slice of State

```
user: {}
```

## Posts Slice of State

```
posts: {
      event: {},
      current: {},
      user: {},
      focus: {},
}
```

## Replies Slice of State

```
replies: {
      posts: {},
      current: {},
      user: {},
      focus: {},
}
```