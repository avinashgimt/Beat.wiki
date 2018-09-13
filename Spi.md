package eduline.avinash.resturent_new;

import android.app.Dialog;
import android.app.ProgressDialog;
import android.content.Context;
import android.content.Intent;
import android.content.SharedPreferences;
import android.os.AsyncTask;
import android.support.v4.view.MenuItemCompat;
import android.support.v7.app.ActionBar;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.AppCompatButton;
import android.text.TextUtils;
import android.util.Log;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.widget.AdapterView;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RelativeLayout;
import android.widget.Spinner;
import android.widget.TextView;
import android.widget.Toast;

import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.StringRequest;
import com.android.volley.toolbox.Volley;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.Map;

import gr.escsoft.michaelprimez.searchablespinner.SearchableSpinner;
import gr.escsoft.michaelprimez.searchablespinner.interfaces.OnItemSelectedListener;
import okhttp3.OkHttpClient;

public class SearchRestaurent extends AppCompatActivity {
    public Spinner Statelist,Citylist;
    private RequestQueue mQueue;
    ProgressDialog dialog;
    String id=null;
    private String TAG = SearchRestaurent.class.getSimpleName();
    String  val,contact;
    Dialog order,otpdialog;
    String cityid=null;
    Button click;
    private ArrayList<String> arrayList;
    private ArrayList<String> arrayListCity;
    private JSONArray result,cityserult;
    public static final String   Cityid="CityId";
    public static final String CityName ="CityName";
    public static final String Stateid="StateId";
    public static final String JSON_ARRAY = "Result";
    public static final String JSON_ARRAYCITY = "Result";
    public static final String StateName ="StateName";
    @Override
    protected void onCreate(Bundle savedInstanceState)
    {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_search_restaurent);
       Statelist=(Spinner)findViewById(R.id.item);
        Citylist=(Spinner)findViewById(R.id.City);
        ActionBar actionBar=getSupportActionBar ();
     actionBar.setTitle ("COMIDO");
click=(Button)findViewById (R.id.submit);
        mQueue = VolleySingleton.getInstance(this).getRequestQueue();

        arrayList = new ArrayList<String>();
        arrayListCity= new ArrayList<String>();

        Statelist.setOnItemSelectedListener (new AdapterView.OnItemSelectedListener () {
            @Override
            public void onItemSelected(AdapterView<?> adapterView, View view, int i, long l) {
                Statelist_pogition(i);
                CityList();
            }

            @Override
            public void onNothingSelected(AdapterView<?> adapterView) {

            }
        });

        Citylist.setOnItemSelectedListener (new AdapterView.OnItemSelectedListener () {
            @Override
            public void onItemSelected(AdapterView<?> adapterView, View view, int i, long l) {
                Cityist_pogition(i);
            }

            @Override
            public void onNothingSelected(AdapterView<?> adapterView) {

            }
        });

click.setOnClickListener (new View.OnClickListener () {
    @Override
    public void onClick(View view) {
        if(cityid ==null)
        {
            Toast.makeText (SearchRestaurent.this,"Select City",Toast.LENGTH_SHORT).show ();
        }
        else
        if(cityid!=null)
        {
            Intent intent=new Intent(SearchRestaurent.this,Resturen_list.class);
            intent.putExtra ("cityid",cityid);
            startActivity(intent);
        }

    }
});
Refresh();
    }

    private void Refresh() {
        if(id ==null)
        {
          FILTER ();
        }
    }

    @Override
    public void onResume(){
        super.onResume();
        Netconnection();
        //  MyApplication.getInstance().setConnectivityListener(this);
    }

    private void Netconnection() {


        dialog = new ProgressDialog(SearchRestaurent.this);

        dialog.setMessage("Loading....");
        dialog.setCancelable (false);
        dialog.show();

        if(Validation.isOnline(getApplicationContext())){
          //  new StateAsynTask ().execute ();

          FILTER();
            //  (Menus_items.this).onResume();
        } else
        if(!Validation.isOnline(getApplicationContext()))
        {

            Toast.makeText(SearchRestaurent.this, "Check net connection!", Toast.LENGTH_SHORT).show();
            dialog.dismiss ();
            Intent startMain = new Intent(Intent.ACTION_MAIN);
            startMain.addCategory(Intent.CATEGORY_HOME);
            startMain.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            startActivity(startMain);
        }
    }
public class StateAsynTask extends AsyncTask<Void, Void, Void>
{
    @Override
    protected void onPreExecute() {
        super.onPreExecute();
        // Showing progress dialog
        dialog = new ProgressDialog(SearchRestaurent.this);

        dialog.setMessage("Loading....");
        dialog.setCancelable (false);
        dialog.show();

    }
    @Override
    protected Void doInBackground(Void... arg0) {
        HttpHandler sh = new HttpHandler();
        String url="http://rajeshwaribsr.edulines.in/api/pos/mobile/stateinfo";
        // Making a request to url and getting response
        String jsonStr = sh.makeServiceCall(url);
        Log.e(TAG, "Response from url: " + jsonStr);
        if (jsonStr != null) {
            try {
                JSONObject jsonObj = new JSONObject(jsonStr);

                // Getting JSON Array node
                 result = jsonObj.getJSONArray(JSON_ARRAY);

                // looping through All Contacts
                for (int i = 0; i <  result.length(); i++) {


                    try {
                        JSONObject json = result.getJSONObject (i);
                        arrayList.add (json.getString (StateName));

                    } catch (JSONException e) {
                        e.printStackTrace ();
                    }
                    // arrayList.add(0,"Select Employee");
                  //  Statelist.setAdapter(new ArrayAdapter<String> (SearchRestaurent.this, android.R.layout.simple_spinner_dropdown_item, arrayList));

                }
            } catch (final JSONException e) {
                Log.e(TAG, "Json parsing error: " + e.getMessage());
                runOnUiThread(new Runnable() {
                    @Override
                    public void run() {
                        Toast.makeText(getApplicationContext(),
                                "Json parsing error: " + e.getMessage(),
                                Toast.LENGTH_LONG)
                                .show();
                    }
                });

            }

        } else {
            Log.e(TAG, "Couldn't get json from server.");
            runOnUiThread(new Runnable() {
                @Override
                public void run() {
                    Toast.makeText(getApplicationContext(),
                            "Couldn't get json from server. Check LogCat for possible errors!",
                            Toast.LENGTH_LONG)
                            .show();
                }
            });

        }

        return null;
    }

    @Override
    protected void onPostExecute(Void result) {
        super.onPostExecute (result);
        if (dialog.isShowing())
            dialog.dismiss();
        Statelist.setAdapter(new ArrayAdapter<String> (SearchRestaurent.this, android.R.layout.simple_spinner_dropdown_item, arrayList));

    }
}
    private void FILTER() {

        String filter_url="http://rajeshwaribsr.edulines.in/api/pos/mobile/stateinfo";

        StringRequest stringRequest = new StringRequest(Request.Method.GET,filter_url,
                new Response.Listener<String>() {
                    @Override
                    public void onResponse(String response) {
                        JSONObject j = null;
                        arrayList.clear ();
                        try {
                            j = new JSONObject(response);
                            result = j.getJSONArray(JSON_ARRAY);


                            resturandetails(result);
                        } catch (JSONException e) {
                            e.printStackTrace();
                        }
                        dialog.dismiss();
                    }
                },
                new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                        dialog.dismiss();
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

    private void resturandetails(JSONArray j) {
        for (int i = 0; i < j.length(); i++)
            try {
                JSONObject json = j.getJSONObject (i);
                arrayList.add (json.getString (StateName));

            } catch (JSONException e) {
                e.printStackTrace ();
            }
        // arrayList.add(0,"Select Employee");
        Statelist.setAdapter(new ArrayAdapter<String> (SearchRestaurent.this, android.R.layout.simple_spinner_dropdown_item, arrayList));


    }


    private String Statelist_pogition(int position) {
        try {
            //Getting object of given index
            JSONObject json = result.getJSONObject(position);
            if(id==null)
            {
              Netconnection ();
            }
            //Fetching name from that object
            id = json.getString(Stateid);
          //  Toast.makeText (SearchRestaurent.this,id,Toast.LENGTH_SHORT).show ();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        //Returning the name
        return id;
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
                        dialog.dismiss();
                    }
                },
                new Response.ErrorListener() {
                    @Override
                    public void onErrorResponse(VolleyError error) {
                        dialog.dismiss();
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
        Citylist.setAdapter(new ArrayAdapter<String> (SearchRestaurent.this, android.R.layout.simple_spinner_dropdown_item, arrayListCity));


    }

    private String Cityist_pogition(int position) {

        try {
            //Getting object of given index
            JSONObject json = cityserult.getJSONObject(position);
            //Fetching name from that object
            cityid = json.getString(Cityid);

            SharedPreferences pref = getApplicationContext().getSharedPreferences(Config.CITY_ID, 0);
            SharedPreferences.Editor editor = pref.edit();
            editor.putString("CityId", String.valueOf (  cityid));
            editor.commit();
          // Toast.makeText (SearchRestaurent.this,cityid,Toast.LENGTH_SHORT).show ();
        } catch (JSONException e) {
            e.printStackTrace();
        }
        //Returning the name
        return cityid;
    }


    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.admin,menu);



        return super.onCreateOptionsMenu(menu);
    }


    @Override
    public boolean onOptionsItemSelected(MenuItem item) {

        int id = item.getItemId();
        if (id==R.id.admin)
        {
            Intent intent=new Intent(this,Admin_login.class);

            startActivity(intent);
        }
        if (id==R.id.order)


        {

            Contact();

        }
        if (id==R.id.about_us)


        {

            Intent intent=new Intent(this,About_us.class);

            startActivity(intent);

        }

        return super.onOptionsItemSelected(item);
    }

    private void Contact() {
        final EditText phone;
        AppCompatButton confirm;
        order=new Dialog (this);
        order.setContentView(R.layout.order);
        phone=(EditText)order.findViewById (R.id.editTextOtp);
        order.show ();
        confirm=(AppCompatButton)order.findViewById (R.id.buttonConfirm);
        confirm.setOnClickListener (new View.OnClickListener () {
            @Override
            public void onClick(View view) {
                contact =phone.getText().toString();
                if (Validation.validateMinMobile(contact)) {
                    phone.setError("Min 10 no");
                    phone.requestFocus();
                    return;
                }
                if (Validation.validateMaxMobile (contact)) {
                    phone.setError("Max 10 no");
                    phone.requestFocus();
                    return;
                }
                else
                {
                    generatePIN(contact);
                    otp();
                    //volleycall(name,phone,address,email,password,view);
                }
                order.dismiss ();
//                Intent intent=new Intent(Menus_items.this,Orderlist.class);
//                intent.putExtra ("adminid",contact);
//
//                startActivity(intent);
//                Toast.makeText (Menus_items.this,contact,Toast.LENGTH_SHORT);

            }
        });
    }
    public void generatePIN(String phone) {

        val = ""+((int)(Math.random()*9000)+1000);
      // Toast.makeText (SearchRestaurent.this,  val,Toast.LENGTH_SHORT).show ();
        String msg="Please use this Comido OTP - "+val+" Regarding booking.";
        String url="http://prosms.edulines.in/sendsms.jsp?user=demoedu&password=66dd872da9XX&mobiles="+phone+"&sms="+msg+"&senderid=WEBEDU&accusage=1&unicode=1&smstype=normal";

      //  String url ="http://sms.edulinesoftech.com/sendsms.jsp?user=demoedu&password=demoedu&mobiles="+phone+"&sms="+msg+"&senderid=WEBEDU";
        StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {
                try{
                    JSONObject jsonObject=new JSONObject(response);
                    Toast.makeText (SearchRestaurent.this, "success",Toast.LENGTH_SHORT).show ();

                }
                catch (JSONException e)
                {e.printStackTrace();}
                //  progressBar.setVisibility(View.GONE);

//
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                Toast.makeText(SearchRestaurent.this, "back to home", Toast.LENGTH_SHORT).show();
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
        RequestQueue requestQueue = Volley.newRequestQueue(SearchRestaurent.this);


        requestQueue.add(stringRequest);

    }

    public void otp() {
        final EditText otp;
        final AppCompatButton confirm;
        otpdialog=new Dialog (this);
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
                if (Validation.validateMinOTP (otptext)) {
                    otp.setError("Max. 4 digit");
                    otp.requestFocus();
                    return;
                }
                String     match=otp.getText().toString();
                check(match);

            }
        });

    }
    public void check( String match) {
        View view = null;
        int gen_otp=Integer.parseInt (match);
        int mat_ptp=Integer.parseInt (val);
        if(gen_otp==mat_ptp)
        {
            //Toast.makeText (Menus_items.this,  "match",Toast.LENGTH_SHORT).show ();
            otpdialog.dismiss ();
            send();

        }
        if(gen_otp!=mat_ptp)
        {
            Toast.makeText (SearchRestaurent.this,  "Please check OTP!",Toast.LENGTH_SHORT).show ();
        }

    }

    private void send() {
        Intent intent=new Intent(SearchRestaurent.this,Orderlist.class);
        intent.putExtra ("contact",contact);

        startActivity(intent);
       // Toast.makeText (SearchRestaurent.this,contact,Toast.LENGTH_SHORT);
    }


    public void onBackPressed() {
        Intent startMain = new Intent(Intent.ACTION_MAIN);
        startMain.addCategory(Intent.CATEGORY_HOME);
        startMain.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        startActivity(startMain);
    }


}
