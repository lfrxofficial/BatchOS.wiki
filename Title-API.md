# Title API (TAPI)

## 📌 Purpose  
Sets the window title using a predefined variable. Useful for naming your app's command line window.

## Usage
1. Set the `can` variable to the desired window title.
2. Call `goto api.batchos.titleapi` to apply the title.
3. Always include `goto wfc` at the end of your program.

## Example

```batch
:example
set can=Example App
goto api.batchos.titleapi

:example_afterset
echo Hi, I am an example!
echo Made by LFRXs
goto wfc
```

## Notes
- `can` = name of your app shown in the window title.
- `goto wfc` is **required** in every program for proper flow.