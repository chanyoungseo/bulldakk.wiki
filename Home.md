# LAB 2
### Activity_main.xml
***
    <?xml version="1.0" encoding="utf-8"?>
    <ScrollView
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:id="@+id/myScrollView1"
    android:layout_width="match_parent"
    android:layout_height="match_parent">
    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent"
        android:orientation="vertical"
        android:id="@+id/myLinearLayoutVertical">
        <!-- Make widget to enter a name -->
        <EditText
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:hint="이름"
            android:id="@+id/editText1"/>
        <!-- Make widget to enter a age -->
        <EditText
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:hint="나이"
            android:id="@+id/editText2"/>
        <!-- Make button to deliver information -->
        <Button
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="추가"
            android:layout_gravity="center"
            android:id="@+id/button1"/>
    </LinearLayout>
    </ScrollView>
### Activity_main2.xml
***
    <?xml version="1.0" encoding="utf-8"?>
    <LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:tools="http://schemas.android.com/tools"
    android:id="@+id/activity_main"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="@android:color/holo_green_light">
    <!-- Make button to return to main page -->
    <Button
        android:id="@+id/button2"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="돌아가기"
        android:layout_gravity="center"
        />
    </LinearLayout>
### MainActivity.java
***
    package com.example.jonathan.baebul;

        import android.content.Intent;
        import android.os.Bundle;
        import android.support.v7.app.AppCompatActivity;
        import android.view.View;
        import android.widget.Button;
        import android.widget.EditText;
        import android.widget.Toast;
    public class MainActivity extends AppCompatActivity {
    EditText name,age;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        name = (EditText)findViewById(R.id.editText1);
        age = (EditText)findViewById(R.id.editText2);
        Button button1 = (Button) findViewById(R.id.button1);
        /*
        When button clicked, send information of name and age to Main2Activity.java.
         */
        button1.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View view) {

                Intent intent = new Intent (getApplicationContext(), Main2Activity.class);
                String ln=name.getText().toString();
                name.setText("");
                String la=age.getText().toString();
                age.setText("");
                intent.putExtra("ln", ln);
                intent.putExtra("la", la);
                setResult(RESULT_OK, intent);
                startActivityForResult(intent, 1);
            }
        });
    }
    }
### Main2Activity.java
***

    package com.example.jonathan.baebul;

    import android.content.Intent;
        import android.os.Bundle;
        import android.support.v7.app.AppCompatActivity;
        import android.view.View;
        import android.widget.Button;
        import android.widget.Toast;

    public class Main2Activity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main2);

        Button button0 = (Button) findViewById(R.id.button2);
        Intent pi = getIntent();
        /*
        If intent is coming, get string value 'name' and 'age'.
        If name is empty, Toast message "Please insert name" and finish.
        If age is empty, Toast message "Please insert age" and finish.
        else Toast message "Student info: 'name', 'age'".
         */
        if(pi!=null)
        {
            String name = pi.getStringExtra("ln");

            String age = pi.getStringExtra("la");
            if(name.isEmpty())
            {
                Toast.makeText(getApplicationContext(), "Please insert name", Toast.LENGTH_LONG).show();
                finish();
            }
            else if(age.isEmpty())
            {
                Toast.makeText(getApplicationContext(), "Please insert age", Toast.LENGTH_LONG).show();
                finish();
            }
            else
                Toast.makeText(getApplicationContext(), "Student info: "+name+", " +age, Toast.LENGTH_LONG).show();
        }
        /*
        If button clicked, return to main.
         */
        button0.setOnClickListener(new View.OnClickListener() {

            @Override
            public void onClick(View view) {
                finish();
            }

        });
    }
    }