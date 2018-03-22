Macro tags should be defined on the second last line of the note:

```
# mock_note
===
:Example of expected note format



{macro:textbooks} {colour:blue}
{code}
===
```

These will be used to identify the tab for which the note will be stored.

The config file which should be introduced in the future should have the set default tab e.g. `general` notes without a `macro` should appear in general.

This config file should be editable in the fscap interface - in the future.

### Interface:

The interface should show available macros with a tab at the top of the UI. Tabbing through these macros should be done with `ctrl+arrow_key`.

Showing the whole macro name at the top won't be scalable, this to move to something that automatically resizes.

### Config Macros:

We should have [configurable functionality](https://github.com/GiantsLoveDeathMetal/foolscap/issues/179) for Macro Tags. The example below shows the ordering of the tabs and the style of sorting the notes.

```yaml
ordering:
  general: 1
meetups:
  sorting=date_created
general:
  sorting=frequency
```

### Example Macros:

 - general
 - textbooks
 - work
 - Conferences