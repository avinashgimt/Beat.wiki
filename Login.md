package eduline.avinash.resturent_new;

import android.annotation.SuppressLint;
import android.app.AlertDialog;
import android.app.Dialog;
import android.app.ProgressDialog;
import android.content.Context;
import android.content.DialogInterface;
import android.content.Intent;
import android.content.SharedPreferences;
import android.content.res.ColorStateList;
import android.graphics.Color;
import android.graphics.drawable.RippleDrawable;
import android.preference.PreferenceManager;
import android.support.design.widget.Snackbar;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.AppCompatButton;
import android.text.TextUtils;
import android.util.Log;
import android.view.LayoutInflater;
import android.view.MotionEvent;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.EditText;
import android.widget.FrameLayout;
import android.widget.LinearLayout;
import android.widget.RadioButton;
import android.widget.RelativeLayout;
import android.widget.TextView;
import android.widget.Toast;

import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.RetryPolicy;
import com.android.volley.VolleyError;
import com.android.volley.VolleyLog;
import com.android.volley.toolbox.JsonObjectRequest;
import com.android.volley.toolbox.StringRequest;
import com.android.volley.toolbox.Volley;
import com.google.gson.Gson;
import com.google.gson.GsonBuilder;
import com.scottyab.showhidepasswordedittext.ShowHidePasswordEditText;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;
import java.util.jar.JarException;

import cn.xm.weidongjian.progressbuttonlib.ProgressButton;
import gr.escsoft.michaelprimez.searchablespinner.SearchableSpinner;
import gr.escsoft.michaelprimez.searchablespinner.interfaces.OnItemSelectedListener;

public class Admin_login extends AppCompatActivity {
FrameLayout login;
TextView Reg,forgetpass;
    SharedPreferences vender,dboy;
    private RippleDrawable rippleDrawable;
    ProgressButton reges;
    int count =0;
    public SearchableSpinner Statelist,Citylist;
    private RequestQueue mQueue;
    ShowHidePasswordEditText showHidePasswordEditText;
    String id=null;
    private ArrayList<String> arrayList;
    private ArrayList<String> arrayListCity;
    private JSONArray result,cityserult;
    public static final String   Cityid="CityId";
    public static final String CityName ="CityName";
    public static final String   Stateid="StateId";
    public static final String JSON_ARRAY = "Result";
    public static final String JSON_ARRAYCITY = "Result";
    public static final String StateName ="StateName";
    public static final String PREFS_NAME = "preferences";
    private static final String PREF_PASSWORD = "Password";
    private static final String PREF_UNAME = "Username";
    AlertDialog alertDialog1;
    public String regId, x,y;
    private static final String r1 = "r";
    private static final String y1 = "y";
    private final String DefaultUnameValue = "";
    private String UnameValue;

    private final String DefaultPasswordValue = "";
    private String PasswordValue;
    Dialog otpdialog, confirmDialog;
    CharSequence[] values = {" Vendor "," Delivery Boy "};
    private static final String TAG="event";
    private  RequestQueue requestQueue;
EditText u,ph,code,con,adds,emails,otp,firm,gst,prefix,edUsername,edPassword;
    String val;
TextView loginclick;
    private static final String x1 = "x";
    String firmname, name,phone,address,email,password,confirm,city,state;
    String gstno=null;
    String billprifix=null;
    SharedPreferences settings;
    @SuppressLint("WrongViewCast")
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_admin_login);
        edUsername  = (EditText) findViewById(R.id.id);
        vender = getSharedPreferences("login",MODE_PRIVATE);
       dboy = getSharedPreferences("login",MODE_PRIVATE);
        //rippleDrawable = (RippleDrawable) Reg.getBackground();

        showHidePasswordEditText = (ShowHidePasswordEditText) findViewById(R.id.passwordshow);
        loginclick=(TextView)findViewById (R.id.loginclick);
        login=(FrameLayout)findViewById(R.id.logo);
forgetpass=(TextView)findViewById (R.id.forget);
        arrayList = new ArrayList<String>();
        arrayListCity= new ArrayList<String>();
loginclick.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {
        LOGIN ();
    }
});
forgetpass.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {
        Intent intent = new Intent(Admin_login.this,Forget_password.class);

        startActivity(intent);
    }
});
        otpdialog=new Dialog (this);
        confirmDialog=new Dialog (this);

Reg=(TextView)findViewById (R.id.reg);

Reg.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {
        Intent intent = new Intent(Admin_login.this,VenderRegestration.class);

        startActivity(intent);
    }

   
});

        login.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

LOGIN();

            }
        });
        displayFirebaseRegId();

    }

    private void LOGIN() {
        String uname  = edUsername.getText().toString();
        String pass = showHidePasswordEditText.getText().toString();
        if (TextUtils.isEmpty(uname)) {
            edUsername.setError("Please enter your username");
            edUsername.requestFocus();
            return;
        }
        if (Validation.validateMaxItemName (uname)) {
            edUsername.setError("Please enter your correct username");
            edUsername.requestFocus();
            return;
        }
//        if (Validation.validatePassword (password)) {
//            edUsername.setError("Please enter your username");
//            edUsername.requestFocus();
//            return;
//        }

        if (TextUtils.isEmpty(pass)) {
            showHidePasswordEditText.setError("Please enter your password");
            showHidePasswordEditText.requestFocus();
            return;
        }
        if (Validation.validatePassword (pass))
        {
            showHidePasswordEditText.setError("Strength weak");
            showHidePasswordEditText.requestFocus();
            return;
        }
        if (Validation.validateMaxPassword  (pass)) {
            showHidePasswordEditText.setError("Max 15 digit ");
            showHidePasswordEditText.requestFocus();
            return;
        }

//                if(uname.equals("avinash") && pass.equals("awasthi"))
//                {
//                    Intent intent = new Intent(Admin_login.this,User_Profile.class);
//                    intent.putExtra("username",edUsername.getText().toString());
//                    startActivity(intent);
//                }
        else
        {
            //Toast.makeText(Admin_login.this, "Invalid Usename password pair.", Toast.LENGTH_LONG).show();
            CreateAlertDialogWithRadioButtonGroup(uname,pass);
        }

    }

    private void displayFirebaseRegId() {
        SharedPreferences pref = getApplicationContext().getSharedPreferences(Config.SHARED_PREF, 0);
     regId = pref.getString("regId", null);
        Log.e(TAG, "Firebase reg id: " + regId);
        if (!TextUtils.isEmpty(regId))
        {

        }
        // Toast.makeText (this,"ID="+regId,Toast.LENGTH_SHORT).show ();
        else
        {

        }
           // Toast.makeText (this,"SORRY!",Toast.LENGTH_SHORT).show ();
    }

    private void CreateAlertDialogWithRadioButtonGroup(final String uname, final String pass) {


        AlertDialog.Builder builder = new AlertDialog.Builder(Admin_login.this);

       // builder.setTitle("Select Your Choice");

        builder.setCancelable(false);
        builder.setSingleChoiceItems(values, -1, new DialogInterface.OnClickListener() {

            public void onClick(DialogInterface dialog, int item) {




                switch (item) {
                    case 0:

                        Login (uname,pass);

                        break;
                    case 1:

                        Boy(uname,pass);
                        break;

//
                }
                alertDialog1.dismiss();

            }
        });
        alertDialog1 = builder.create();
        alertDialog1.show();

    }

    private void Boy(String uname, String pass) {
        String LOGIN_URL = "http://rajeshwaribsr.edulines.in/api/pos/mobile/poslogin" ;
        String LOGIN_URL1 = LOGIN_URL + "/" + uname;
        String LOGIN_URL2 = LOGIN_URL1 + "/" + pass+"/"+"b";

        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL2, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {

                GsonBuilder builder = new GsonBuilder();
                Gson mGson = builder.create();
                DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                String status = demoModel.get$id();
                //String status=demoModel.get$message();
                if (status.equals("1"))
                {
                    String schandstu = demoModel.getMessage();
                    String[] sch = schandstu.split("/");
                    String schoolId = sch[0];
                    String studentId = sch[1];
                    x = schoolId;
                    y = studentId;
                    dboy.edit().putBoolean("logged_in",true).apply();
                    Intent intent = new Intent(Admin_login.this,Check.class);
                    intent.putExtra("obj", x);
                    //intent.putExtra("obj2", y);
                    startActivity(intent);

                    finish();

                    //Toast.makeText(Admin_login.this,schandstu, Toast.LENGTH_SHORT).show();
                    //storing the user in shared preferences
                    store(x);
                }

            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {


                if (count==0)
                { count=count+1;
                    Toast.makeText(Admin_login.this, "Connection error!", Toast.LENGTH_SHORT).show();
                }
                else

                if (count>0){
                    Toast.makeText(Admin_login.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                }

                count=count+1;
                //   bookLoading.setVisibility(View.GONE);
            }

        }) {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        };
        RequestQueue requestQueue = Volley.newRequestQueue(Admin_login.this);
        requestQueue.add(stringRequest);

    }

    private void Login(String uname, String pass)
    {
        String LOGIN_URL = "http://rajeshwaribsr.edulines.in/api/pos/mobile/poslogin" ;
        String LOGIN_URL1 = LOGIN_URL + "/" + uname;
        String LOGIN_URL2 = LOGIN_URL1 + "/" + pass+"/"+"a";

        StringRequest stringRequest = new StringRequest(Request.Method.GET, LOGIN_URL2, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {
                try {
                    GsonBuilder builder = new GsonBuilder();
                    Gson mGson = builder.create();
                    DemoModel demoModel = mGson.fromJson(response, DemoModel.class);
                    String status = demoModel.get$id();

                    String message=demoModel.getMessage ();

                        if (status.equals("1")) {
                            message = demoModel.getMessage();
                            String[] sch = message.split("/");
                            String schoolId = sch[0];
                            String studentId = sch[1];
                            x = schoolId;
                            y = studentId;
                            vender.edit().putBoolean("logged_out",true).apply();
                            Intent intent = new Intent(Admin_login.this,User_Dashbord.class);
                            intent.putExtra("obj", x);
                            startActivity(intent);

                            finish();

                            //  Toast.makeText(Admin_login.this,schandstu, Toast.LENGTH_SHORT).show();
                            //storing the user in shared preferences
                            store(x);
                        }
                } catch (Exception e) {
                    Toast.makeText(Admin_login.this,"Please contact us to login!", Toast.LENGTH_LONG).show();
                    Intent intent=new Intent(Admin_login.this,About_us.class);
                    startActivity(intent);
                    e.printStackTrace ();
                }
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {


                if (count==0)
                { count=count+1;
                    Toast.makeText(Admin_login.this, "Please click again....", Toast.LENGTH_SHORT).show();
                }
                else

                if (count>0){
                    Toast.makeText(Admin_login.this, "Wrong Cridential....", Toast.LENGTH_SHORT).show();
                }

                count=count+1;
             //   bookLoading.setVisibility(View.GONE);
            }

        }) {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        };
        RequestQueue requestQueue = Volley.newRequestQueue(Admin_login.this);
        requestQueue.add(stringRequest);
    }

    private void store(String x) {
        SharedPreferences preferences = PreferenceManager.getDefaultSharedPreferences (this);
        SharedPreferences.Editor editor = preferences.edit();
        editor.putString(x1,x);
        editor.apply();
    }

    public void Registration() {
        TextView txtclose;
      //  RelativeLayout rip;

        //Creating a view to get the dialog box
       // View confirmDialog = li.inflate(R.layout.regestration_dialog, null);
       confirmDialog.setContentView(R.layout.regestration_dialog);
      // rip=(RelativeLayout)confirmDialog.findViewById (R.id.Rip);
        txtclose =(TextView) confirmDialog.findViewById(R.id.close);
        u=(EditText)confirmDialog.findViewById (R.id.user);
       ph=(EditText)confirmDialog.findViewById (R.id.phone);
        code=(EditText)confirmDialog.findViewById (R.id.password);
       firm=(EditText)confirmDialog.findViewById (R.id.firm);
       gst=(EditText)confirmDialog.findViewById (R.id.GSTNo);
        Statelist=(SearchableSpinner)confirmDialog.findViewById(R.id.item);
        Citylist=(SearchableSpinner)confirmDialog.findViewById(R.id.city);
        con=(EditText)confirmDialog.findViewById (R.id.confirm);
        adds=(EditText)confirmDialog.findViewById (R.id.added);
       emails=(EditText)confirmDialog.findViewById (R.id.email);

       confirmDialog.show ();
reges=(ProgressButton)confirmDialog.findViewById (R.id.regs);
reges.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {

        REG();

    }
});
        txtclose.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                confirmDialog.dismiss();
            }
        });
        Statelist.setOnItemSelectedListener(new OnItemSelectedListener () {
            @Override
            public void onItemSelected(View view, int position, long id) {
              //  Statelist_pogition(position);
                // getvalue(position);
                // StudentList(position);
                CityList();
                //  dialog.show ();
            }

            @Override
            public void onNothingSelected() {

            }
        });
        Citylist.setOnItemSelectedListener(new OnItemSelectedListener () {
            @Override
            public void onItemSelected(View view, int position, long id) {
                Cityist_pogition(position);
                // getvalue(position);
                // StudentList(position);

                // dialog.show ();
            }

            @Override
            public void onNothingSelected()
            {

            }
        });
    }





    private void CityList() {
        String filter_url="http://rajeshwaribsr.edulines.in/api/pos/mobile/cityinfo/"+id;

        StringRequest stringRequest = new StringRequest(Request.Method.GET,filter_url,
                new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        JSONObject j = null;
                        try {
                            j = new JSONObject(response);
                            cityserult = j.getJSONArray(JSON_ARRAYCITY);
                            City(cityserult);
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }

                    }
                },
                new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {

                    }
                })
        {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        } ;

        RequestQueue requestQueue = Volley.newRequestQueue(this);
        requestQueue.add(stringRequest);

    }
    private void City(JSONArray j) {
        arrayListCity.clear ();
        for (int i = 0; i < j.length(); i++)
            try {
                JSONObject json = j.getJSONObject (i);
                arrayListCity.add (json.getString (CityName));

            } catch (JSONException e) {
                e.printStackTrace ();
            }
        // arrayList.add(0,"Select Employee");
        Citylist.setAdapter(new ArrayAdapter<String> (Admin_login.this, android.R.layout.simple_spinner_dropdown_item, arrayListCity));


    }

    private String Cityist_pogition(int position) {

        try {
            //Getting object of given index
            JSONObject json = result.getJSONObject(position);
            //Fetching name from that object
            id = json.getString(Cityid);
        } catch (JSONException e) {
            e.printStackTrace();
        }
        //Returning the name
        return id;
    }

    public void otp() {

        AppCompatButton confirm;
        otpdialog.setContentView(R.layout.otp_dialog);
        otp=(EditText)otpdialog.findViewById (R.id.editTextOtp);
        otpdialog.show ();

        confirm=(AppCompatButton)otpdialog.findViewById (R.id.buttonConfirm);
confirm.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {

        String otptext =otp.getText().toString();
        if (TextUtils.isEmpty(otptext)) {
            otp.setError("Please enter your name");
            otp.requestFocus();
            return;
        }
        String     match=otp.getText().toString();
        check(match);
        otpdialog.dismiss ();
    }
});

    }

    public void check(String match) {
        View view = null;
        int gen_otp=Integer.parseInt (match);
        int mat_ptp=Integer.parseInt (val);
        if(gen_otp==mat_ptp)
        {
            Toast.makeText (Admin_login.this,  "match",Toast.LENGTH_SHORT).show ();
            reges.startRotate ();
           // volleycall();

        }

    }

   public void REG() {
        name = u.getText().toString();

        phone= ph.getText().toString();
        address = adds.getText().toString();
        email = emails.getText().toString();
         password = code.getText().toString().trim ();
        confirm = con.getText().toString().trim ();
       firmname = firm.getText().toString().trim ();
       gstno = gst.getText().toString().trim ();
      // billprifix =prefix.getText().toString().trim ();
        if (TextUtils.isEmpty(name)) {
            u.setError("Please enter your Firm Name");
            u.requestFocus();
            return;
                   }
       if (TextUtils.isEmpty(CityName)) {
           Toast.makeText (Admin_login.this,  "Select City",Toast.LENGTH_SHORT).show ();
           return;
       }
        if (TextUtils.isEmpty(phone)) {
            ph.setError("Please enter your Address");
            ph.requestFocus();
        return;
        }

        if (!Validation.validateMinGST (address)) {
            adds.setError("wrong pattern");
            adds.requestFocus();
            return;
        }
       if (!Validation.validateEmail (gstno)) {
           gst.setError("Wrong Email Id");

           gst.requestFocus();
        return;
       }

        if (TextUtils.isEmpty(email)) {
            emails.setError("Enter your  Name");
            emails.requestFocus();
        return;
        }
        if (TextUtils.isEmpty(password))
        {
           code.setError("Please enter your password");
            code.requestFocus();
            return;
        }
       if (Validation.validateMinMobile (firmname))
       {
           firm.setError("Please enter your Contact No");
           firm.requestFocus();
           return;
       }
       if (Validation.validateMaxMobile (firmname))
       {
           firm.setError("Please enter your Contact No");
           firm.requestFocus();
           return;
       }
        if (Validation.validatePassword (password))
        {
            code.setError("Short Password");
            code.requestFocus();
            return;
        }
        if(!password.equals(confirm)) {
            con.setError("Confirm Password");
            con.requestFocus();
            return;
            //Set Message that password is not equal
        }
       if(name.equals("") || phone.equals("") || address.equals("")||gstno.equals("")||email.equals("")||password.equals("")||firmname.equals("")||confirm.equals(""))
       {
           Toast.makeText(Admin_login.this,"Fields Must Not Be Blank",Toast.LENGTH_SHORT).show();
       }
        else
        {
            generatePIN(phone);
            otp();
            //volleycall(name,phone,address,email,password,view);
        }

    }

   public void generatePIN(String phone) {

        val = ""+((int)(Math.random()*9000)+1000);
       Toast.makeText (Admin_login.this,  val,Toast.LENGTH_SHORT).show ();


       String msg="This is your FOOD HUT  OTP - "+val+" Regarding booking.";
       String url ="http://sms.edulinesoftech.com/sendsms.jsp?user=demoedu&password=demoedu&mobiles="+phone+"&sms="+msg+"&senderid=WEBEDU";
       StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
           @Override
           public void onResponse(String response) {
               try{
                   JSONObject jsonObject=new JSONObject(response);
                   Toast.makeText (Admin_login.this, "success",Toast.LENGTH_SHORT).show ();




               }catch (JSONException e)
               {e.printStackTrace();}
               //  progressBar.setVisibility(View.GONE);

//
           }
       }, new Response.ErrorListener() {
           @Override
           public void onErrorResponse(VolleyError error) {
               Toast.makeText(Admin_login.this, "back to home", Toast.LENGTH_SHORT).show();
               //   dialog.dismiss();
           }
       }
       )
       {
           @Override
           public Map<String, String> getHeaders() throws AuthFailureError {
               HashMap<String, String> headers = new HashMap<String, String>();

               headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

               return headers;
           }

       } ;

       ;
       RequestQueue requestQueue = Volley.newRequestQueue(Admin_login.this);


       requestQueue.add(stringRequest);

   }

   private void OTP(String phone,String val) {
        String mob="8303293579";
        String msg="This is your FOOD HUT  OTP - "+val+" Regarding booking.";
        String url = "http://sms.edulinesoftech.com/sendsms.jsp?user=demoedu&password=demoedu&mobiles="+ phone +"&sms="+ msg+"&senderid=WEBEDU";
        StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {
                try{
                    JSONObject jsonObject=new JSONObject(response);
                    Toast.makeText (Admin_login.this, "success",Toast.LENGTH_SHORT).show ();




                }catch (JSONException e)
                {e.printStackTrace();}
                //  progressBar.setVisibility(View.GONE);

//
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                Toast.makeText(Admin_login.this, "back to home", Toast.LENGTH_SHORT).show();
                //   dialog.dismiss();
            }
        }
        )
        {
            @Override
            public Map<String, String> getHeaders() throws AuthFailureError {
                HashMap<String, String> headers = new HashMap<String, String>();

                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");

                return headers;
            }

        } ;

        ;
        RequestQueue requestQueue = Volley.newRequestQueue(Admin_login.this);


        requestQueue.add(stringRequest);

    }



//    public void volleycall() {
//
//        String url = "http://rajeshwaribsr.edulines.in/api/pos/mobile/admin/insert";
//        Map<String,String> params = new HashMap<String,String> ();
//        params.put("FirmName",name);
//        params.put("GSTNo", address);
//        params.put("CityId", Cityid);
//        params.put("Address", phone);
//        params.put("AdminName", email);
//        params.put("Password", password);
//        params.put("MobileNo", firmname);
//        params.put("EmailId", gstno);
//        params.put("RegId", regId);
////        params.put("AdminName",name);
////        params.put("Address", address);
////        params.put("MobileNo", phone);
////        params.put("EmailId", email);
////        params.put("Password", password);
////        params.put("FirmName", firmname);
////        params.put("GSTNo", gstno);
////        params.put("BillPrefix", billprifix);
//        Log.d(TAG,"Json:"+new JSONObject(params));
//
//        JsonObjectRequest  postRequest = new JsonObjectRequest(Request.Method.POST, url, new JSONObject(params),
//                new Response.Listener<JSONObject>() {
//
//                    @Override
//                    public void onResponse(JSONObject response) {
////                        Snackbar snackbar = Snackbar.make(view, "Save Successfully", Snackbar.LENGTH_SHORT);
////                        View snackBarView = snackbar.getView();
////                        snackBarView.setBackgroundColor(Color.BLACK);
////                        TextView textView = (TextView) snackBarView.findViewById(android.support.design.R.id.snackbar_text);
////                        textView.setTextColor(Color.YELLOW);
////                        snackbar.show();
//                        reges.setBackgroundColor (Color.parseColor ("#006600"));
//                        reges.setBackgroundResource (R.drawable.buttonstyle);
//reges.setText ("Save");
//                         //Toast.makeText (Admin_login.this, "Save Successfully",Toast.LENGTH_SHORT).show ();
//reges.stop ();
//                    }
//                }, new Response.ErrorListener() {
//
//            @Override
//            public void onErrorResponse(VolleyError error) {
//
////                Snackbar snackbar = Snackbar.make(view, "You already registered", Snackbar.LENGTH_SHORT);
////                View snackBarView = snackbar.getView();
////                snackBarView.setBackgroundColor(Color.BLACK);
////                TextView textView = (TextView) snackBarView.findViewById(android.support.design.R.id.snackbar_text);
////                textView.setTextColor(Color.YELLOW);
////                snackbar.show();
//                Toast.makeText (Admin_login.this, "You already registered",Toast.LENGTH_SHORT).show ();
//            }})
//        {
//            @Override
//            public Map<String, String> getHeaders() throws AuthFailureError {
//                HashMap<String, String> headers = new HashMap<String, String>();
//                headers.put ("Content-Type","application/json; charset=utf-8");
//                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");
//
//                return headers;
//            }}
//                ;
//        postRequest.setRetryPolicy(new RetryPolicy () {
//            @Override
//            public int getCurrentTimeout() {
//                return 50000;
//            }
//
//            @Override
//            public int getCurrentRetryCount() {
//                return 50000;
//            }
//
//            @Override
//            public void retry(VolleyError error) throws VolleyError {
//
//            }
//        });
//        RequestQueue queue = Volley.newRequestQueue(Admin_login.this);
//        queue.add( postRequest);
//
//    }

    @Override
    public void onBackPressed() {
        final Context context = this;
        Intent i = new Intent(this, SearchRestaurent.class);


        startActivity(i);
    }
    @Override
    public void onPause() {

        super.onPause();
        savePreferences();
    }
    private void savePreferences() {
        SharedPreferences settings = getSharedPreferences(PREFS_NAME,Context.MODE_PRIVATE);
        SharedPreferences.Editor editor = settings.edit();
        UnameValue = edUsername.getText().toString();
        PasswordValue =showHidePasswordEditText.getText().toString();
        editor.remove(PREF_UNAME);
        editor.remove(PREF_PASSWORD);
        editor.putString(PREF_UNAME,UnameValue);
        editor.putString(PREF_PASSWORD, PasswordValue);
        editor.putString(y1,y);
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


        UnameValue = settings.getString(PREF_UNAME,UnameValue);
        PasswordValue = settings.getString(PREF_PASSWORD,PasswordValue);
        x = settings.getString(r1,x);
        y = settings.getString(y1,y);
//        SharedPreferences preferences = PreferenceManager.getDefaultSharedPreferences (this);
//        SharedPreferences.Editor editor = preferences.edit();
//        editor.putString(x1,x);

        edUsername.setText(UnameValue);
        showHidePasswordEditText.setText(PasswordValue);
//
//        if(dboy.getBoolean("logged_in",false)){
//            Intent intent = new Intent(Admin_login.this,Check.class);
//            intent.putExtra("obj", x1);
//            startActivity(intent);
//        }
//        else
//
//        if(vender.getBoolean("logged_out",false)){
//            Intent intent = new Intent(Admin_login.this,User_Dashbord.class);
//            intent.putExtra("obj", x1);
//            startActivity(intent);
//        }
//

    }
}

