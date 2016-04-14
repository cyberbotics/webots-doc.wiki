# Extended Markdown

## Basics

All the common Markdown features are supported. Showdown is used to convert Markdown to HTML, so the showdown demo is a perfect example of the basic features:

http://showdownjs.github.io/demo/


## Anchors


## Extensions

Some extensions have been written to manage particular cases.

### Variables

Dynamic variables can be used, thanks to the following pattern:

``{{ variableName }}```

The supported variables are:

```
{
  webots : {
    version : {
      major : 8,
      minor : 4,
      bugfix : 1
    }
  },
  date : {
    year : 2016
  }
}
```

For example:

```
{{webots.version.major}}.{{webots.version.minor}}.{{webots.version.bugfix}}
```

is converted to:

```
8.4.1
```

### Figures

### API

