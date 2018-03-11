Here's an example activity that shows a calculator dialog on a button click.

```java
public class MainActivity extends Activity implements CalcDialog.CalcDialogCallback {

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
                calcDialog.show(getFragmentManager(), "calc_dialog");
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

## Calculator settings
Many settings are available for the dialog, see [Calculator settings](https://github.com/maltaisn/calcdialoglib/wiki/Calculator-settings).

## Screenshots
Coming soon