# Experiment: Addition of Two Numbers Using Android Studio

## AIM

To develop a simple Android application that accepts two numbers from the user, calculates their sum, and displays the result in a text box using Android Studio.

## SOFTWARE REQUIREMENTS

- Android Studio
- Java Programming Language
- XML
- Android Emulator or Android Device

## APPLICATION DESCRIPTION

This application performs the addition of two integer numbers entered by the user.

The application provides two input fields to receive numbers, an ADD button to perform the calculation, and a result field to display the summation value.

A student identification TextView is displayed at the top of the application.

**Student Details:**
- Name: ISRAVEL Y
- Register Number: 212225240054

## ALGORITHM

**Step 1:** Open Android Studio and create a new Android project.

**Step 2:** Select Java as the programming language and configure the project.

**Step 3:** Design the user interface using `ConstraintLayout` in `activity_main.xml`.

**Step 4:** Add the following components:
- TextView for student identification.
- EditText for entering the first number.
- EditText for entering the second number.
- Button to perform addition.
- TextView to display the result label.
- EditText to display the summation value.

**Step 5:** Open `MainActivity.java` and initialize all UI components using `findViewById()`.

**Step 6:** Implement an `OnClickListener` for the ADD button.

**Step 7:** Read the two input values and convert them into integers.

**Step 8:** Calculate the sum and display the result in the result EditText.

**Step 9:** Handle empty and invalid inputs using Toast messages.

**Step 10:** Save, build, and run the application.

## PROGRAM

### 1. MainActivity.java

The Java program performs the following operations:

- Initializes the input fields, result field, and ADD button.
- Retrieves the values entered by the user.
- Checks whether either input field is empty.
- Converts the input values into integers using `Integer.parseInt()`.
- Calculates their sum using addition.
- Displays the result using `setText()`.
- Handles invalid number formats using `try-catch`.
- Displays Toast messages for invalid or empty inputs.

```java
package com.example.addition_of_two_numbers;

import android.os.Bundle;
import android.widget.Button;
import android.widget.EditText;
import android.widget.Toast;

import androidx.appcompat.app.AppCompatActivity;
import androidx.core.graphics.Insets;
import androidx.core.view.ViewCompat;
import androidx.core.view.WindowCompat;
import androidx.core.view.WindowInsetsCompat;

public class MainActivity extends AppCompatActivity {

    private EditText etFirstNumber;
    private EditText etSecondNumber;
    private EditText etResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        WindowCompat.enableEdgeToEdge(getWindow());
        setContentView(R.layout.activity_main);
        ViewCompat.setOnApplyWindowInsetsListener(findViewById(R.id.main), (v, insets) -> {
            Insets systemBars = insets.getInsets(WindowInsetsCompat.Type.systemBars());
            v.setPadding(systemBars.left, systemBars.top, systemBars.right, systemBars.bottom);
            return insets;
        });

        etFirstNumber = findViewById(R.id.etFirstNumber);
        etSecondNumber = findViewById(R.id.etSecondNumber);
        etResult = findViewById(R.id.etResult);
        Button btnAdd = findViewById(R.id.btnAdd);

        btnAdd.setOnClickListener(v -> addNumbers());
    }

    private void addNumbers() {
        String firstInput = etFirstNumber.getText().toString().trim();
        String secondInput = etSecondNumber.getText().toString().trim();

        if (firstInput.isEmpty() || secondInput.isEmpty()) {
            etResult.setText("");
            Toast.makeText(this, R.string.error_empty_inputs, Toast.LENGTH_SHORT).show();
            return;
        }

        try {
            int firstNumber = Integer.parseInt(firstInput);
            int secondNumber = Integer.parseInt(secondInput);
            long sum = (long) firstNumber + secondNumber;
            etResult.setText(String.valueOf(sum));
        } catch (NumberFormatException e) {
            etResult.setText("");
            Toast.makeText(this, R.string.error_invalid_number, Toast.LENGTH_SHORT).show();
        }
    }
}

```



### 2. activity_main.xml

The user interface is designed using `ConstraintLayout`.

The layout contains:
- Student identification TextView.
- First number input field.
- Second number input field.
- ADD button.
- Result label.
- Non-editable result field.

All components are positioned using ConstraintLayout constraints.

```xml

<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:background="@color/white"
    tools:context=".MainActivity">

    <TextView
        android:id="@+id/tvHeader"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="24dp"
        android:layout_marginTop="24dp"
        android:layout_marginEnd="24dp"
        android:gravity="center"
        android:text="@string/student_header"
        android:textColor="@color/black"
        android:textSize="18sp"
        android:textStyle="bold"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toTopOf="parent" />

    <TextView
        android:id="@+id/tvFirstNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="32dp"
        android:text="@string/enter_first_number"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="@id/etFirstNumber"
        app:layout_constraintStart_toStartOf="@id/etFirstNumber"
        app:layout_constraintTop_toBottomOf="@id/tvHeader" />

    <EditText
        android:id="@+id/etFirstNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="32dp"
        android:backgroundTint="@color/black"
        android:hint="@string/hint_first_number"
        android:importantForAutofill="no"
        android:inputType="numberSigned"
        android:minHeight="48dp"
        android:textColor="@color/black"
        android:textColorHint="@color/hint_gray"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvFirstNumber"
        app:layout_constraintWidth_max="360dp" />

    <TextView
        android:id="@+id/tvSecondNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="16dp"
        android:text="@string/enter_second_number"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="@id/etSecondNumber"
        app:layout_constraintStart_toStartOf="@id/etSecondNumber"
        app:layout_constraintTop_toBottomOf="@id/etFirstNumber" />

    <EditText
        android:id="@+id/etSecondNumber"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="32dp"
        android:backgroundTint="@color/black"
        android:hint="@string/hint_second_number"
        android:importantForAutofill="no"
        android:inputType="numberSigned"
        android:minHeight="48dp"
        android:textColor="@color/black"
        android:textColorHint="@color/hint_gray"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvSecondNumber"
        app:layout_constraintWidth_max="360dp" />

    <Button
        android:id="@+id/btnAdd"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:minWidth="160dp"
        android:minHeight="48dp"
        android:text="@string/add_button"
        android:textColor="@color/white"
        android:textSize="16sp"
        app:backgroundTint="@color/accent_blue"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/etSecondNumber" />

    <TextView
        android:id="@+id/tvResult"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginTop="24dp"
        android:text="@string/result_label"
        android:textColor="@color/black"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="@id/etResult"
        app:layout_constraintStart_toStartOf="@id/etResult"
        app:layout_constraintTop_toBottomOf="@id/btnAdd" />

    <EditText
        android:id="@+id/etResult"
        android:layout_width="0dp"
        android:layout_height="wrap_content"
        android:layout_marginStart="32dp"
        android:layout_marginTop="8dp"
        android:layout_marginEnd="32dp"
        android:backgroundTint="@color/black"
        android:clickable="false"
        android:cursorVisible="false"
        android:focusable="false"
        android:focusableInTouchMode="false"
        android:hint="@string/hint_result"
        android:importantForAutofill="no"
        android:inputType="none"
        android:longClickable="false"
        android:minHeight="48dp"
        android:textColor="@color/black"
        android:textColorHint="@color/hint_gray"
        android:textSize="16sp"
        app:layout_constraintEnd_toEndOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintTop_toBottomOf="@id/tvResult"
        app:layout_constraintWidth_max="360dp" />

</androidx.constraintlayout.widget.ConstraintLayout>


```

### 3. AndroidManifest.xml

The AndroidManifest.xml file declares `MainActivity` as the launcher activity of the application.

## APPLICATION WORKING

1. Launch the application.
2. Enter the first number.
3. Enter the second number.
4. Click the ADD button.
5. The application calculates the sum.
6. The summation value is displayed in the result text box.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools">

    <application
        android:allowBackup="true"
        android:dataExtractionRules="@xml/data_extraction_rules"
        android:fullBackupContent="@xml/backup_rules"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:roundIcon="@mipmap/ic_launcher_round"
        android:supportsRtl="true"
        android:theme="@style/Theme.Addition_of_two_numbers">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```



## OUTPUT

<img width="1917" height="1078" alt="Screenshot 2026-12-10 094028" src="https://github.com/user-attachments/assets/c7fe47ad-01c8-4967-9355-d4205d069d3b" />

<img width="1917" height="1077" alt="Screenshot 2026-12-10 094120" src="https://github.com/user-attachments/assets/9841f8bb-0a8f-40fd-902d-cc53fda5fbd2" />


## RESULT

Thus, a simple Android application for the addition of two numbers was successfully developed and executed using Java and XML with ConstraintLayout in Android Studio..
