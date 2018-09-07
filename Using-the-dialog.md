Here's an example activity that shows a calculator dialog on a button click.

```java
public class MainActivity extends AppCompatActivity implements CalcDialog.CalcDialogCallback {

    private BigDecimal value;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        value = null;

        final CalcDialog calcDialog = new CalcDialog();
        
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
    public void onValueEntered(BigDecimal value) {
        // The calculator dialog returned a value
        Toast.makeText(this, value.toPlainString(), Toast.LENGTH_SHORT).show();
    }
}
```

To show the picker, you should call these two methods:

- `dialog.setValue(BigDecimal value)`: Set the initial value to show. You can set `null` to initialize the dialog with no value and 0 will be shown. You must call this method every time the dialog is shown because the initial value gets reset when the dialog is dismissed.
- `picker.show(FragmentManager fm, String tag)`: Shows the DialogFragment.

The result is returned via the `CalcDialogCallback` in method `onValueEntered(BigDecimal value)`. If calculator didn't strip trailing zeroes, you can call `CalcDialog.stripTrailingZeroes(BigDecimal)` to strip them. To format the value to a String, use [`BigDecimal.toPlainString()`](https://docs.oracle.com/javase/7/docs/api/java/math/BigDecimal.html#toPlainString()). To format the value to a currency String you could use: `NumberFormat.getCurrencyInstance(Locale).format(BigDecimal)`. Android also offers [extensive number and currency formatting utils](https://developer.android.com/reference/android/icu/text/NumberFormat.html) for API >= 24.

## Calculator settings
Many settings are available for the dialog, see [Calculator settings](https://github.com/maltaisn/calcdialoglib/wiki/Calculator-settings).

## Screenshot
<img src="https://github.com/maltaisn/calcdialoglib/blob/master/screenshots/demo.gif?raw=true" alt="Demo" width="400px"/>
