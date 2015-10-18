This page keeps track of all the modifications done to MDwiki so as to be replicated in case of upgrading.

## Open Sans font made standard for all themes
Right after `<style type="text/css">` added:
```
*:not(code) { font-family: 'Open Sans', sans-serif !important; }
```
