

### Prefer `dcc.Link` over `html.A`
Using `dcc.Link` means that the url will change, but the entire webpage won't reload. That leads to a much more responsive app. It also prevents creating a new database link on every page load.

`html.A` will create a link that loads an entirely new webpage - required for external links (i.e. linking to outside the app) but should not be used to navigate within the app without a good reason.


### Prefer Bootstrap css over `style`
This app uses bootstrap css (see https://bootswatch.com/minty/ for examples of what it looks like).
(css controls the look-and-feel of a website)

Bootstrap classes provide pre-set style definitions which scale intelligently to any size display. Using `style` can sometimes be necessary, but use it sparingly.

Bootstrap classes are specified with a space-separated list of class names in the `className` parameter - e.g. `html.Button(children, className="btn btn-lg btn-primary btn-block")`.


### App urls and links between pages are centrally defined
See [Defining app structure](https://github.com/MartinHowarth/metaswitch-tinder/wiki/Defining-app-structure)


### Page names and tab names must be globally unique
Page names (and urls) are defined by the module name of files (modules) in the `tabs` directory (package).

Tabs are defined by the names of files (modules) in the `tabs` directory (package).

Names of tabs and pages must be globally unique. If necessary this restriction can probably be lifted, but it allows for simple app layout definitions with this restriction.
