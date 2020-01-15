There are two concepts important to Stylist's function: Rules and Styles.

A rule is a single check which may be made against a piece of source code. e.g. Has the `implicit` keyword been specified in all appropriate places?"

A style, on the other hand, is a set of rules of interest to a particular group of developers. For instance the LFRic style includes the "missing implicit" rule and the "trailing white space rule."

## Styles

Styles are defined in `stylist/style.py` and derive from the abstract `Style` class. They tend to contain only a constructor which defines a list of rules and passes it up to their parent.

### Extending an Existing Style

Just add an instance of the rule you want to add to the appropriate list. You may need to import the module it lives in, or not if it is already there.

For instance:

```diff
 class LFRicStyle(Style):
    '''
    LFRic project's list of rules.
    '''
    def __init__(self):
        rules = [stylist.fortran.FortranCharacterset(),
                 stylist.rule.TrailingWhitespace(),
-                stylist.fortran.MissingImplicit('none')
+                stylist.fortran.MissingImplicit('none'),
+                stylist.fortran.MissingOnly(ignore=['pfunit_mod', 'xios'])]
        super(LFRicStyle, self).__init__(rules)
```

### Adding a New Style

As intimated above, this a simple matter of creating a new class inheriting from the `Style` parent.

```python
class SpecialStyle(Style):
    '''
    LFRic project's list of rules.
    '''
    def __init__(self):
        rules = [stylist.fortran.FortranCharacterset(),
                 stylist.rule.TrailingWhitespace(),
                 stylist.fortran.MissingImplicit('none')]
        super(SpecialStyle, self).__init__(rules)
```

With that in place function `process(...)` in `__main__.py` needs to be updated. The new style can either replace LFRicStyle or be run in addition.

```diff
 def process(candidates: List[str]) -> List[Issue]:
     '''
     Examines files for style compliance.
 
     Any directories specified will be descended looking for files to examine.
     '''
-    styles = [LFRicStyle()]
+    styles = [LFRicStyle(), SpecialStyle()]
     ...
```

### Future Work

Obviously having the styles hardcoded like this is not desirable. It is okay for initial development, to get things going, but eventually we would want to move to a more flexible approach.

Tickets #8, #13 and #14 cover this work.
