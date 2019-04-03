# Backoffice

|Tag|
|---|
|`7-backoffice`|

Last but not least: How to develop you Backoffice extensions efficiently.

First, activate the various debug / develop modes and disable any kind of resource caching
in your local properties. (check `hybris/config/local.properties` for the full
property set)

You can find the details in [Backoffice Framework Hot Deployment](https://help.hybris.com/1808/hcd/8b48115b86691014991ad2131153834f.html)

## Use a groovy class as widget controller

To rapidly prototype a custom widget, you can define a groovy file that should be
used as widget controller in the `definition.xml` of the widget:

```xml
<widget-definition ... id="com.customwidget">
    ...
    <!--groovy file must be next to the definition.xml-->
    <controller class="CustomWidgetController.groovy"/>
</widget-definition>
```

The controller is re-compiled on every page refresh in the browser, even Spring
dependencies are injected correctly!

Unfortunately, this only works for Widgets, for Actions or Editors you have to
leverage either DCEVM or JRebel or the Backoffice Hot Deployment.

## How to hot swap

Here are the minimal required steps to perform some common scenarios.

**Note** The "Dev Toolbar" is the minimal required action you have to press.

So for example, you added a new widget and also changed `custombackoffice-backoffice-widgets.xml`, 
you only need to press the "X" button after you have built your extension.

And, to be clear, the hot swapping via the Dev Toolbar only works for the stuff
located under `custombackoffice/backoffice/`!

**Change to widget/action/editor `definition.xml`, resources (images...), labels**

Basically any change inside a widget, action or editor folder

1. Build custom extension
   ```
   cd hybris/bin/custom/custombackoffice
   ant build
   ```

1. Dev Toolbar: M

**Change of properties/labels in `custombackoffice-backoffice-labels/`**

1. Dev Toolbar: L

**Change to any `*.sass` file**

1. Recompile sass files
    ```
    cd hybris/bin/platform
    ant sasscompile
    ```
1. Reload backoffice in browser

**Change to `*-backoffice-config.xml` or `*-backoffice-widgets.xml`**

1. Dev Toolbar: X

**Change Widget / Action / Editor controller implementation**

For widgets, you can leverage the groovy controller as described above.

For actions and editors, you can either...

1. Build custom extension
   ```
   cd hybris/bin/custom/custombackoffice
   ant build
   ```
1. Dev Toolbar: M (this also reloads Spring correctly)

or...

1. Hot swap via JRebel / DCEVM

Again, hot swapping via DCEVM doesn't work for everything related to Spring (new
beans, dependency injection etc).

## Undocumented feature: extension_common.scss

If you want to inject a global css file into the backoffice, for example to override
some out-of-the-box styles or to use common styles across all widgets, create a file as follows:

`<extension>/backoffice/resources/cng/css/<extension>_common.scss`

The file must be named `<extensionname>_backoffice.scss` and the folder must also
match.

If such a file exists, is added to the stylesheets of the backoffice.\
For examples check `platformbackoffice_common.scss` or `pcmbackoffice_common.scss`

## SCSS vs. CSS

You can use either css files or scss files for styling your backoffice extension.

**SCSS**

*Pro*

- Easier to maintain
- Richer / more possibilities

*Con*

- Needs to be built -> slower

**CSS**

*Pro*

- simple
- quick to use (change file, refresh browser -> see change)

*Con*

- maintenance nightmare

## Configuration for a user or a user group

The `principal` attribute of a `<context>` tag is matched against `Employee.uid` and then against all the `UserGroup.uid` that the user belongs to.

So a specific configuration for a user/usergroup has to match against that

There is also the concept of "authorities", but that's **not** used for per-widget configuration, but for the overall structure of the backoffice, what widgets that are available. Those are matched against `BackofficeRole.authorities`

```xml
<context component="perspective-view-switcher" principal="usergroup">
    <y:view-switcher xmlns:y="http://www.hybris.com/cockpitng/config/viewSwitcher">
<!-- here is a pitfall: this authority tag matches against BackofficeRole.authorities-->
<!-- so you need to define the authority, too!-->
        <y:authority name="authorityofbackofficerole">
            <y:view id="hmc2"/>
        </y:authority>
    </y:view-switcher>
</context>
```

