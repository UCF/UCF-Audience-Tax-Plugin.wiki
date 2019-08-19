## `[if-audience]`

The `if-audience` shortcode allows for blocks of content to be displayed conditionally, based on the value of the `audience` parameter. The shortcode takes a single parameter, `audiences`, which determines which audience or audiences will see the content.

### Parameters

| Attribute | Description | Default |
| --- | --- | --- |
| `audiences` | Determines the audience(s) that the content will be displayed to. | `all` |
| `audience` | Alias for `audiences`. | `all` |

By default, there are two values added when the Audience plugin is activated: "All" and "Not Set". Both of these values can be used with this shortcode, along with other defined audiences.

#### "All" Audience

When using the `all` audience, the content will explicitly be displayed to all users. This has to same effect as simply not using the shortcode at all, and just having the content in the editor normally.

#### "Not Set" Audience

The `not-set` audience is intended to allow for content to be displayed when the user does not have an audience value assigned. This audience can be used to display content that will help determine the user's audience or just to provide general information that is not audience specific, while displaying more targeted content when the audience it known.

### Examples

The following content would only be displayed to users with the audience "Student" set:

```
[if-audience audience="student"]
This is some content specifically for students.
[/if-audience]
```

In the following example, a general content block is defined for when the audience is not known, and specific blocks defined for "student" and "parent" audiences:

```
[if-audience audience="not-set"]
This is content that if very general and not specific to any one group.
[/if-audience]
[if-audience audience="student"]
This is content that is specifically for students.
[/if-audience]
[if-audience audience="parent"]
This is content that is specifically for parents.
[/if-audience]
This is content that everyone will see.
```