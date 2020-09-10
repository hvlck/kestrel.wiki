This page currently serves as planning and documentation for Kestrel Query Language (or **KQL**).

## Specifying Tabs to Search

`domain:{{url}}` - searches only on items with the specified {{url}} (chainable)
`domain:github.com`

`tabs:all` - searches all tabs

`tabs:window` - searches all tabs in the current window

`tabs:pinned` - searches pinned tabs

`tabs:current` - searches only the current tab (this is the default; it doesn't need to be specified)

### Excluding Tabs

Just add a `-` before the rule; e.g. `-domain:github.com`.

## Escaping

## Searching Metadata

`metadata:author:{{name}}` - will exclude sites whose <meta name="{{author}}" /> tags don't match

`metadata:title:{{title}}` - will exclude sites whose title doesn't match