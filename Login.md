package eduline.avinash.collage;

import android.app.AlertDialog;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.content.SharedPreferences;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
import android.os.Bundle;
import android.support.v7.app.AppCompatActivity;
import android.text.method.PasswordTransformationMethod;
import android.view.View;
import android.view.View.OnClickListener;
import android.widget.Button;
import android.widget.CheckBox;
import android.widget.CompoundButton;
import android.widget.EditText;
import android.widget.Toast;

import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.StringRequest;
import com.android.volley.toolbox.Volley;
import com.example.circulardialog.CDialog;
import com.example.circulardialog.extras.CDConstants;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.victor.loading.book.BookLoading;

import java.util.Calendar;
import java.util.HashMap;
import java.util.Map;



public class Home extends AppCompatActivity {


    int count =0;
 public String x,y,z;

    Button loginBtn;
    EditText email, password, code;
    AlertDialog alertDialog1;
    CheckBox showpassword;
    final Calendar c = Calendar.getInstance();
    final    int year = c.get(Calendar.YEAR);
    // int YEAR=year-1;
     final int month = c.get(Calendar.MONTH)+1;

    //  final  int month = c.get(Calendar.MONTH);
    final long day = c.get(Calendar.DAY_OF_MONTH);
    CharSequence[] values = {" PRINCIPAL "," FACULTY "," STUDENT ","MANAGNMENT"};
    public static final String PREFS_NAME = "preferences";
    private static final String PREF_SCODE = "Code";
    private static final String PREF_UNAME = "Username";
    private static final String x1 = "x";
    private static final String y1 = "y";
    private static final String PREF_PASSWORD = "Password";
    private final String DefaultScodeValue = "";
    public  String ScodeValue;

    private final String DefaultUnameValue = "";
    private String UnameValue;

    private final String DefaultPasswordValue = "";
    private String PasswordValue;
    private BookLoading bookLoading;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_home);
        loginBtn = (Button) findViewById(R.id.loginBtn);
        password = (EditText) findViewById(R.id.password);
        code = (EditText) findViewById(R.id.spinner);
        email = (EditText) findViewById(R.id.email);


        addListenerOnButton();

        bookLoading= (BookLoading) findViewById(R.id.bookloading);
        bookLoading.setVisibility(View.GONE);
        showpassword = (CheckBox) findViewById(R.id.showpassword);
        showpassword.setOnCheckedChangeListener(new CompoundButton.OnCheckedChangeListener() {

            @Override
            public void onCheckedChanged(CompoundButton buttonView, boolean isChecked) {
                if (isChecked)
                    password.setTransformationMethod(null);
                else
                    password.setTransformationMethod(PasswordTransformationMethod.getInstance());
            }
        });

        if(isConnectingToInternet(Home.this))
        {
            // new CDialog (this).createAlert("NET CONNECTION ",
//                CDConstants.WARNING,   // Type of dialog
//                CDConstants.LARGE)    //  size of dialog
//                .setAnimation(CDConstants.SCALE_FROM_BOTTOM_TO_TOP)
//            //    .setBackgroundColor (Color.parseColor ("#FF192901"))
//                //  Animation for enter/exit
//                .setDuration(6000)   // in milliseconds
//                .setTextSize(CDConstants.LARGE_TEXT_SIZE)  // CDConstants.LARGE_TEXT_SIZE, CDConstants.NORMAL_TEXT_SIZE
//                .show();
            //Toast.makeText(getApplicationContext(),"internet is available",Toast.LENGTH_LONG).show();
        }
        else {
             new CDialog (this).createAlert("NET CONNECTION ",
                CDConstants.WARNING,   // Type of dialog
                CDConstants.LARGE)    //  size of dialog
                .setAnimation(CDConstants.SCALE_FROM_BOTTOM_TO_TOP)
            //    .setBackgroundColor (Color.parseColor ("#FF192901"))
                //  Animation for enter/exit
                .setDuration(6000)   // in milliseconds
                .setTextSize(CDConstants.LARGE_TEXT_SIZE)  // CDConstants.LARGE_TEXT_SIZE, CDConstants.NORMAL_TEXT_SIZE
                .show();
        }

    }
    public static boolean isConnectingToInternet(Context context)
    {
        ConnectivityManager connectivity =
                (ConnectivityManager) context.getSystemService(
                        Context.CONNECTIVITY_SERVICE);
        if (connectivity != null)
        {
            NetworkInfo[] info = connectivity.getAllNetworkInfo();
            if (info != null)
                for (int i = 0; i < info.length; i++)
                    if (info[i].getState() == NetworkInfo.State.CONNECTED)
                    {
                        return true;
                    }
        }
        return false;
    }

    public void addListenerOnButton() {
        loginBtn.setOnClickListener(new OnClickListener() {
            String emailid = email.getText().toString();
            String pass = password.getText().toString();
            String scode = code.getText().toString();
                                        String uName = null;
                                        String uPassword =null;
            @Override
            public void onClick(View v) {
              STUDENT();
             // CreateAlertDialogWithRadioButtonGroup();
            }

            public void CreateAlertDialogWithRadioButtonGroup(){


                AlertDialog.Builder builder = new AlertDialog.Builder(Home.this);

                builder.setTitle("Select Your Choice");

builder.setCancelable(false);
                builder.setSingleChoiceItems(values, -1, new DialogInterface.OnClickListener() {

                    public void onClick(DialogInterface dialog, int item) {

bookLoading.setVisibility(View.VISIBLE);

                        bookLoading.start();
    switch (item) {
        case 0:

            PRINCIPLE();

            break;
        case 1:

            FACULTY();
            break;
        case 2:

            STUDENT();
            break;
        case 3:

            MANAGNMENT();
            break;
//        case 4:
//
//            EDUCARE();
    }

                        alertDialog1.dismiss();
                    }
                });
                alertDialog1 = builder.create();
                alertDialog1.show();

            }
        }
            );
    }

    @Override
    public void onBackPressed() {

        Intent startMain = new Intent(Intent.ACTION_MAIN);
        startMain.addCategory(Intent.CATEGORY_HOME);
       // startMain.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        startActivity(startMain);
    }

    @Override
    public void onPause() {

        super.onPause();
        savePreferences();
    }

    private void savePreferences() {
        SharedPreferences settings = getSharedPreferences(PREFS_NAME,
                Context.MODE_PRIVATE);
        SharedPreferences.Editor editor = settings.edit();

        // Edit and commit
        ScodeValue = code.getText().toString();
        UnameValue = email.getText().toString();
        PasswordValue = password.getText().toString();

        editor.remove(PREF_SCODE);
        editor.remove(PREF_UNAME);
        editor.remove(PREF_PASSWORD);
//        System.out.println("onPause save password: " + ScodeValue);
//        System.out.println("onPause save name: " + UnameValue);
//        System.out.println("onPause save password: " + PasswordValue);
        editor.putString(PREF_SCODE, ScodeValue);
        editor.putString(PREF_UNAME,UnameValue);
        editor.putString(PREF_PASSWORD, PasswordValue);

        editor.putString(y1,y);

        // editor.clear();
        editor.commit();

    }

    @Override
    public void onResume() {
        super.onResume();
        loadPreferences();
    }

    public  void  loadPreferences() {
        SharedPreferences settings = getSharedPreferences(PREFS_NAME,
                Context.MODE_PRIVATE);

        ScodeValue = settings.getString(PREF_SCODE, ScodeValue);
        UnameValue = settings.getString(PREF_UNAME,UnameValue);
        PasswordValue = settings.getString(PREF_PASSWORD,PasswordValue);
       x = settings.getString(x1,x);
        y = settings.getString(y1,y);
        code.setText(ScodeValue);
        email.setText(UnameValue);
        password.setText(PasswordValue);
//        System.out.println("onResume load name: " +ScodeValue );
//        System.out.println("onResume load name: " + UnameValue );
//        System.out.println("onResume load password: " + PasswordValue );
//        Intent intent = new Intent(getApplicationContext(),Profile.class);
//        intent.putExtra("obj", x);
//        intent.putExtra("obj2", y);
//        startActivity(intent);

    }

public  void PRINCIPLE()
{


    String LOGIN_URL = "http://192.168.1.17:8089/api/android/mobile/applogin/" + code.getText().toString();
                String LOGIN_URL1 = LOGIN_URL + "/" + email.getText().toString();
                String LOGIN_URL2 = LOGIN_URL1 + "/" + password.getText().toString();
    String LOGIN_URL3= LOGIN_URL2+"/"+"Principal";

                StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL3, new Response.Listener<String>() {



                    @Override
                    public void onResponse(String response) {

                        GsonBuilder builder = new GsonBuilder();
                        Gson mGson = builder.create();
                        DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                        String status = demoModel.get$id();
                        //String status=demoModel.get$message();
                        if (status.equals("1")) {
                            String schandstu = demoModel.getMessage();
                            String[] sch = schandstu.split("/");
                            String schoolId = sch[0];
                            String studentId = sch[1];
                            String acedmeyId = sch[2];
                            z=acedmeyId;
                            x = schoolId;
                            y = studentId;

SHARE(x, y, z);
                            Intent intent = new Intent(Home.this, PrincipalNew.class);
                            intent.putExtra("obj", x);
                            intent.putExtra("obj2", y);
                            startActivity(intent);

                            finish();

                             //Toast.makeText(Home.this,schoolId+" and "+studentId, Toast.LENGTH_SHORT).show();
                        }
                    }
                }, new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {


                        if (count==0)
                        { count=count+1;
                            Toast.makeText(Home.this, "Please click again....", Toast.LENGTH_SHORT).show();
                        }
                        else

                        if (count>0){
                            Toast.makeText(Home.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                        }

                       count=count+1;
                        bookLoading.setVisibility(View.GONE);
                    }

                }) {
                    @Override
                    public Map<String, String> getHeaders() throws AuthFailureError {
                        HashMap<String, String> headers = new HashMap<String, String>();

                        headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                        return headers;
                    }

                };
                RequestQueue requestQueue = Volley.newRequestQueue(Home.this);
                requestQueue.add(stringRequest);
}



    public void FACULTY()
    {
        String LOGIN_URL = "http://192.168.1.17:8089/api/android/mobile/applogin/" + code.getText().toString();
        String LOGIN_URL1 = LOGIN_URL + "/" + email.getText().toString();
        String LOGIN_URL2 = LOGIN_URL1 + "/" + password.getText().toString();
        String LOGIN_URL3= LOGIN_URL2+"/"+  "Teacher";
        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL3, new Response.Listener<String>() {



            @Override
            public void onResponse(String response) {

                GsonBuilder builder = new GsonBuilder();
                Gson mGson = builder.create();
                DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                String status = demoModel.get$id();
                //String status=demoModel.get$message();
                if (status.equals("1")) {
                    String schandstu = demoModel.getMessage();
                    String[] sch = schandstu.split("/");
                    String schoolId = sch[0];
                    String studentId = sch[1];
                    String acedmeyId = sch[2];
                    z=acedmeyId;
                    x = schoolId;
                    y = studentId;
                    SHARE(x, y, z);
                    Intent intent = new Intent(Home.this, Faculty.class);
                    intent.putExtra("obj", x);
                    intent.putExtra("obj2", y);
                    startActivity(intent);

                    finish();

                    //Toast.makeText(Home.this,schoolId+" and "+studentId, Toast.LENGTH_SHORT).show();
                }
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {

                if (count==0)
                {
                    Toast.makeText(Home.this, "Please click again....", Toast.LENGTH_SHORT).show();
                }
                else

                if (count>0){
                    Toast.makeText(Home.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                }
                count=count+1;
                bookLoading.setVisibility(View.GONE);
            }
        }) {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        };
        RequestQueue requestQueue = Volley.newRequestQueue(Home.this);
        requestQueue.add(stringRequest);
    }
    public void STUDENT()
    {
        bookLoading.setVisibility(View.VISIBLE);
        bookLoading.start();
        String LOGIN_URL = "http://192.168.1.17:8089/api/android/mobile/applogin/" + code.getText().toString();
        String LOGIN_URL1 = LOGIN_URL + "/" + email.getText().toString();
        String LOGIN_URL2 = LOGIN_URL1 + "/" + password.getText().toString();
        String LOGIN_URL3= LOGIN_URL2+"/"+  "Student";
        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL3, new Response.Listener<String>() {



            @Override
            public void onResponse(String response) {

                GsonBuilder builder = new GsonBuilder();
                Gson mGson = builder.create();
                DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                String status = demoModel.get$id();
                //String status=demoModel.get$message();
                if (status.equals("1")) {
                    String schandstu = demoModel.getMessage();
                    String[] sch = schandstu.split("/");
                    String schoolId = sch[0];
                    String studentId = sch[1];
                    String acedmeyId = sch[2];
                    z=acedmeyId;
                    x = schoolId;
                    y = studentId;
                    SHARE(x,y,z);
                    Intent intent = new Intent(Home.this, Homee.class);
                    intent.putExtra("obj", x);
                    intent.putExtra("obj2", y);
                    startActivity(intent);
                    finish();

                    //Toast.makeText(Home.this,schoolId+" and "+studentId, Toast.LENGTH_SHORT).show();
                }
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {

                if (count==0)
                {
                    Toast.makeText(Home.this, "Please click again....", Toast.LENGTH_SHORT).show();
                }
                else

                if (count>0){
                    Toast.makeText(Home.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                }
                count=count+1;
                bookLoading.setVisibility(View.GONE);
            }
        }) {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        };
        RequestQueue requestQueue = Volley.newRequestQueue(Home.this);
        requestQueue.add(stringRequest);
    }
    public void MANAGNMENT()
    {
        String LOGIN_URL = "http://192.168.1.17:8089/api/android/mobile/applogin/" + code.getText().toString();
        String LOGIN_URL1 = LOGIN_URL + "/" + email.getText().toString();
        String LOGIN_URL2 = LOGIN_URL1 + "/" + password.getText().toString();
        String LOGIN_URL3= LOGIN_URL2+"/"+  "Manager";
        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL3, new Response.Listener<String>() {



            @Override
            public void onResponse(String response) {

                GsonBuilder builder = new GsonBuilder();
                Gson mGson = builder.create();
                DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                String status = demoModel.get$id();
                //String status=demoModel.get$message();
                if (status.equals("1")) {
                    String schandstu = demoModel.getMessage();
                    String[] sch = schandstu.split("/");
                    String schoolId = sch[0];
                    String studentId = sch[1];
                    String acedmeyId = sch[2];
                    z=acedmeyId;
                    x = schoolId;
                    y = studentId;
                    SHARE(x, y, z);
                    Intent intent = new Intent(Home.this, Mnagment.class);
                    intent.putExtra("obj", x);
                    intent.putExtra("obj2", y);
                    startActivity(intent);

                    finish();

                    //Toast.makeText(Home.this,schoolId+" and "+studentId, Toast.LENGTH_SHORT).show();
                }
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {

                if (count==0)
                {
                    Toast.makeText(Home.this, "Please click again....", Toast.LENGTH_SHORT).show();
                }
                else

                if (count>0){
                    Toast.makeText(Home.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                }
                count=count+1;
                bookLoading.setVisibility(View.GONE);
            }
        }) {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        };
        RequestQueue requestQueue = Volley.newRequestQueue(Home.this);
        requestQueue.add(stringRequest);
    }
    private void SHARE(String x, String y, String z) {

        SharedPreferences pref = getApplicationContext().getSharedPreferences(Config.SCHOOL_ID, 0);
        SharedPreferences.Editor editor = pref.edit();
        SharedPreferences Id = getApplicationContext().getSharedPreferences(Config. USER_ID, 0);
        SharedPreferences.Editor Ide = Id.edit();
        SharedPreferences AId = getApplicationContext().getSharedPreferences(Config.ACEDMEY_YEAR_ID, 0);
        SharedPreferences.Editor Ad = AId.edit();
        editor.putString("Schoolid", String.valueOf (x));
        Ide.putString("Studentid", String.valueOf (y));
        Ad.putString("Acedmeyearid", String.valueOf (z));
        editor.commit();
        Ide.commit ();
        Ad.commit ();

    }
//    public void EDUCARE()
//    {
//        String LOGIN_URL = "http://192.168.1.17:8089/api/android/mobile/applogin/" + code.getText().toString();
//        String LOGIN_URL1 = LOGIN_URL + "/" + email.getText().toString();
//        String LOGIN_URL2 = LOGIN_URL1 + "/" + password.getText().toString();
//        String LOGIN_URL3= LOGIN_URL2+"/"+  "Educare";
//        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL3, new Response.Listener<String>() {
//
//
//
//            @Override
//            public void onResponse(String response) {
//
//                GsonBuilder builder = new GsonBuilder();
//                Gson mGson = builder.create();
//                DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
//                String status = demoModel.get$id();
//                //String status=demoModel.get$message();
//                if (status.equals("1")) {
//                    String schandstu = demoModel.getMessage();
//                    String[] sch = schandstu.split("/");
//                    String schoolId = sch[0];
//                    String studentId = sch[1];
//                    x = schoolId;
//                    y = studentId;
//
//                    Intent intent = new Intent(Home.this, Educare.class);
//                    intent.putExtra("obj", x);
//                    intent.putExtra("obj2", y);
//                    startActivity(intent);
//
//                    finish();
//
//                    //Toast.makeText(Home.this,schoolId+" and "+studentId, Toast.LENGTH_SHORT).show();
//                }
//            }
//        }, new Response.ErrorListener() {
//            @Override
//            public void onErrorResponse(VolleyError error) {
//
//
//                if (count==0)
//                {
//                    Toast.makeText(Home.this, "Please click again....", Toast.LENGTH_SHORT).show();
//                }
//                else
//
//                    if (count>0){
//                    Toast.makeText(Home.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
//                }
//                count=count+1;
//            }
//        }) {
//            @Override
//            public Map<String, String> getHeaders() throws AuthFailureError {
//                HashMap<String, String> headers = new HashMap<String, String>();
//
//                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");
//
//                return headers;
//            }
//
//        };
//        RequestQueue requestQueue = Volley.newRequestQueue(Home.this);
//        requestQueue.add(stringRequest);
//    }



}