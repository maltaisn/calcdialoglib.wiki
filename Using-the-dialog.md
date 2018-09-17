Here's an example activity that shows a calculator dialog on a button click.

```java
public class MainActivity extends AppCompatActivity implements CalcDialog.CalcDialogCallback {

    private static final int CALC_REQUEST_CODE = 0;

    private BigDecimal value;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        value = null;

        // Create the dialog with a request code to identify it in callback
        final CalcDialog calcDialog = CalcDialog.newInstance(CALC_REQUEST_CODE);
        
        // Open dialog button
        Button btn = findViewById(R.id.btn);
        btn.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                calcDialog.setValue(value);
                calcDialog.show(getSupportFragmentManager(), "calc_dialog");
            }
        });
    }

    @Override
    public void onValueEntered(int requestCode, BigDecimal value) {
        // if (requestCode == CALC_REQUEST_CODE) {} <-- If there were many dialogs, this would be used

        // The calculator dialog returned a value
        Toast.makeText(this, value.toPlainString(), Toast.LENGTH_SHORT).show();
    }
}
```

The dialog must be created with `CalcDialog.newInstance(requestCode)`, never use the constructor directly. To show the picker, you should call these two methods:

- `dialog.setValue(BigDecimal value)`: Set the initial value to show. You can set `null` to initialize the dialog with no value and 0 will be shown. You must call this method every time the dialog is shown because the initial value gets reset when the dialog is dismissed.
- `picker.show(FragmentManager fm, String tag)`: Shows the DialogFragment. To show the dialog in another fragment, use `getChildFragmentManager()`.

The result is returned via the `CalcDialogCallback` in method `onValueEntered(int requestCode, BigDecimal value)`. If calculator didn't strip trailing zeroes, you can call `CalcDialog.stripTrailingZeroes(BigDecimal)` to strip them. To format the value to a String, use [`BigDecimal.toPlainString()`](https://docs.oracle.com/javase/7/docs/api/java/math/BigDecimal.html#toPlainString()). To format the value to a currency String you could use: `NumberFormat.getCurrencyInstance(Locale).format(BigDecimal)`. Android also offers [extensive number and currency formatting utils](https://developer.android.com/reference/android/icu/text/NumberFormat.html) for API >= 24.

## Calculator settings
Many settings are available for the dialog, see [Calculator settings](https://github.com/maltaisn/calcdialoglib/wiki/Calculator-settings).

## Screenshot
<img src="https://github.com/maltaisn/calcdialoglib/blob/master/screenshots/demo.gif?raw=true" alt="Demo" width="400px"/>
