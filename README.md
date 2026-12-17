## EX:NO:05:Develop a program to create a simple calculator using android studio.
## Aim:
To create and design an android application for a simple calculator using android studio.

## EQUIPMENTS REQUIRED:
Android Studio(Latest Version)

## ALGORITHM:

Step 1: Open Android Studio and click on File → New → New Project.

Step 2: Enter the application name as Calculator, select the required Minimum SDK, and click Finish.

Step 3: Select Empty Activity and create the Android project.

Step 4: Design the calculator interface with number and operator buttons in activity_main.xml.

Step 5: Implement addition, subtraction, multiplication, division, clear, delete, and equals operations in MainActivity.java.

Step 6: Use Implicit Intent with ACTION_SEND to share the calculated result with other applications.

Step 7: Save and run the application, perform calculations, and verify the result and sharing functionality.


## PROGRAM:
```
Program to create and design an android application simple calculator using Intent.
Developed by: BLESSING JEFFREY YL
Registeration Number : 212223220014
```
## MainActivity.java:
```
package com.example.simplecalculater;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.TextView;
import androidx.appcompat.app.AppCompatActivity;

public class MainActivity extends AppCompatActivity {

    private EditText editText;
    private TextView resultText;
    private double num1, num2;
    private boolean isAddition, isSubtraction, isMultiplication, isDivision;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        editText = findViewById(R.id.editText2);
        resultText = findViewById(R.id.resultText);
        Button clearButton = findViewById(R.id.clear_text);

        Button addButton = findViewById(R.id.add);
        Button subtractButton = findViewById(R.id.sub);
        Button multiplyButton = findViewById(R.id.mul);
        Button divideButton = findViewById(R.id.div);
        Button equalButton = findViewById(R.id.submit);

        Button num1Button = findViewById(R.id.num1);
        Button num2Button = findViewById(R.id.num2);
        Button num3Button = findViewById(R.id.num3);
        Button num4Button = findViewById(R.id.num4);
        Button num5Button = findViewById(R.id.num5);
        Button num6Button = findViewById(R.id.num6);
        Button num7Button = findViewById(R.id.num7);
        Button num8Button = findViewById(R.id.num8);
        Button num9Button = findViewById(R.id.num9);
        Button zeroButton = findViewById(R.id.zero);
        Button dotButton = findViewById(R.id.dot);

        addButton.setOnClickListener(v -> {
            if (editText.getText().length() > 0) {
                num1 = Double.parseDouble(editText.getText().toString());
                isAddition = true;
                editText.setText("");
            }
        });

        subtractButton.setOnClickListener(v -> {
            if (editText.getText().length() > 0) {
                num1 = Double.parseDouble(editText.getText().toString());
                isSubtraction = true;
                editText.setText("");
            }
        });

        multiplyButton.setOnClickListener(v -> {
            if (editText.getText().length() > 0) {
                num1 = Double.parseDouble(editText.getText().toString());
                isMultiplication = true;
                editText.setText("");
            }
        });

        divideButton.setOnClickListener(v -> {
            if (editText.getText().length() > 0) {
                num1 = Double.parseDouble(editText.getText().toString());
                isDivision = true;
                editText.setText("");
            }
        });

        clearButton.setOnClickListener(v -> {
            editText.setText("");
            resultText.setText("0");
            resetFlags();
        });

        equalButton.setOnClickListener(v -> {
            if (editText.getText().length() > 0) {
                num2 = Double.parseDouble(editText.getText().toString());
                if (isAddition) {
                    resultText.setText(String.valueOf(num1 + num2));
                } else if (isSubtraction) {
                    resultText.setText(String.valueOf(num1 - num2));
                } else if (isMultiplication) {
                    resultText.setText(String.valueOf(num1 * num2));
                } else if (isDivision) {
                    if (num2 != 0) {
                        resultText.setText(String.valueOf(num1 / num2));
                    } else {
                        resultText.setText(getString(R.string.error));
                    }
                }
                resetFlags();
            }
        });

        num1Button.setOnClickListener(v -> editText.append("1"));
        num2Button.setOnClickListener(v -> editText.append("2"));
        num3Button.setOnClickListener(v -> editText.append("3"));
        num4Button.setOnClickListener(v -> editText.append("4"));
        num5Button.setOnClickListener(v -> editText.append("5"));
        num6Button.setOnClickListener(v -> editText.append("6"));
        num7Button.setOnClickListener(v -> editText.append("7"));
        num8Button.setOnClickListener(v -> editText.append("8"));
        num9Button.setOnClickListener(v -> editText.append("9"));
        zeroButton.setOnClickListener(v -> editText.append("0"));

        dotButton.setOnClickListener(v -> {
            if (!editText.getText().toString().contains(".")) {
                editText.append(".");
            }
        });
    }

    private void resetFlags() {
        isAddition = false;
        isSubtraction = false;
        isMultiplication = false;
        isDivision = false;
    }
}
```
## activity_main.xml:
```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="@color/white"
    android:gravity="center"
    android:padding="16dp">

    <EditText
        android:id="@+id/editText2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:textAlignment="center"
        android:focusable="false"
        android:focusableInTouchMode="false"
        android:layout_marginTop="40sp"
        android:textSize="30sp"
        android:inputType="numberDecimal"
        android:hint="@string/enter_value_hint"
        android:importantForAutofill="no" />

    <LinearLayout
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center_horizontal"
        android:layout_marginTop="16dp"
        android:orientation="horizontal">

        <TextView
            android:id="@+id/result"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="20sp"
            android:text="@string/result_prefix" />

        <TextView
            android:id="@+id/resultText"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textSize="20sp"
            android:text="0" />
    </LinearLayout>

    <TableLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp">

        <TableRow
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:gravity="center">

            <Button
                android:id="@+id/num1"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="1" />

            <Button
                android:id="@+id/num2"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="2" />

            <Button
                android:id="@+id/num3"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="3" />

            <Button
                android:id="@+id/add"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="+" />
        </TableRow>

        <TableRow
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:gravity="center">

            <Button
                android:id="@+id/num4"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="4" />

            <Button
                android:id="@+id/num5"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="5" />

            <Button
                android:id="@+id/num6"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="6" />

            <Button
                android:id="@+id/sub"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="-" />
        </TableRow>

        <TableRow
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:gravity="center">

            <Button
                android:id="@+id/num7"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="7" />

            <Button
                android:id="@+id/num8"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="8" />

            <Button
                android:id="@+id/num9"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="9" />

            <Button
                android:id="@+id/mul"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="X" />
        </TableRow>

        <TableRow
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:gravity="center">

            <Button
                android:id="@+id/dot"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="." />

            <Button
                android:id="@+id/zero"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/yellow"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="0" />

            <Button
                android:id="@+id/clear_text"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="@string/clear" />

            <Button
                android:id="@+id/div"
                android:layout_width="wrap_content"
                android:layout_height="wrap_content"
                android:backgroundTint="@color/light_grey"
                android:textSize="15sp"
                android:textColor="@color/black"
                android:text="/" />
        </TableRow>

    </TableLayout>


    <Button
        android:id="@+id/submit"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_gravity="center"
        android:layout_marginTop="40dp"
        android:backgroundTint="@color/yellow"
        android:textSize="15sp"
        android:textColor="@color/black"
        android:text="@string/submit" />
</LinearLayout>```

```
## OUTPUT
<img width="1917" height="1078" alt="Screenshot 2026-08-04 142331" src="https://github.com/user-attachments/assets/a3299145-09bb-4035-91ac-7088f43ac370" />



## RESULT
Thus a Simple Android Application create a simple calculator using Android Studio is developed and executed successfully.
