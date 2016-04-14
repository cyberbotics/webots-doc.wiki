# Extended Markdown

## Basics

All the common Markdown features are supported. Showdown is used to convert Markdown to HTML, so the showdown demo is a perfect example of the basic features:

http://showdownjs.github.io/demo/


## Anchors

### Which objects have an anchor?

**TODO**

### Slugify function




## Extensions

Some extensions have been written to manage particular cases.

### Variables

Dynamic variables can be used following this pattern:

`{{ variableName }}`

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

`{{webots.version.major}}.{{webots.version.minor}}.{{webots.version.bugfix}}`

is converted to:

`8.4.1`


### Figures

Figures with legends can be used following this pattern:

```
%figure "My legend."

![my image](path/to/my/image.png)

%end
```

The legend converted to an anchor thanks to the [slugify function](#slugify-function) (e.g. `#my-legend` is a valid anchor here)


### API

API blocks can be created following this pattern:

```
%api "anchor"

content

%end
```

The API anchor can be used to refer this API in particular.
