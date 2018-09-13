package eduline.avinash.resturent_new;

import android.app.Dialog;
import android.app.ProgressDialog;
import android.content.Context;
import android.content.Intent;
import android.content.SharedPreferences;
import android.graphics.BitmapFactory;
import android.graphics.Color;
import android.net.ConnectivityManager;
import android.net.NetworkInfo;
import eduline.avinash.resturent_new.AppController;
import android.support.design.widget.Snackbar;
import android.support.v4.view.MenuItemCompat;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.AppCompatButton;
import android.support.v7.widget.GridLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.support.v7.widget.Toolbar;
import android.text.TextUtils;
import android.util.Base64;
import android.util.Log;
import android.view.Gravity;
import android.view.Menu;
import android.view.MenuItem;
import android.view.View;
import android.widget.ArrayAdapter;
import android.widget.Button;
import android.widget.EditText;
import android.widget.RelativeLayout;
import android.widget.TextView;
import android.widget.Toast;

import com.afollestad.materialdialogs.MaterialDialog;
import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.RetryPolicy;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.StringRequest;
import com.android.volley.toolbox.Volley;
import com.fxn.cue.Cue;
import com.fxn.cue.enums.Duration;
import com.fxn.cue.enums.Type;
import com.google.android.gms.common.api.Api;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

import gr.escsoft.michaelprimez.searchablespinner.SearchableSpinner;
import gr.escsoft.michaelprimez.searchablespinner.interfaces.OnItemSelectedListener;

public class Menus_items extends AppCompatActivity  {
    private Type type = Type.PRIMARY;
    private int gravity = Gravity.BOTTOM;
    private GridLayoutManager lLayout;
    Itemadapter rcAdapter;
    Dialog order, otpdialog;
    Intent intent;
    Dialog add_item_check;
    private ArrayList<String> arrayList;
    public  static List<Product> mCartList=new ArrayList<> ();
    private static String TAG = Menus_items.class.getSimpleName();
    List<Itemmodel> rowListItem = new ArrayList<Itemmodel>();
    //private static  List<Itemmodel>cart;
    int count;
    String  val,contact;
    String adminid,cityid;
    private JSONArray result;
    String name=null;;
    public static final String   resturantid="AdminId";
    public static final String JSON_ARRAY = "Result";
    public static final String Resturantname ="FirmName";
    Dialog filter;
    ProgressDialog dialog;
            View view;
    private RequestQueue mQueue;
  //  public static int count;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_menus_items);

        Intent i=getIntent ();
       adminid=i.getStringExtra ("Adminid");
        cityid=i.getStringExtra ("Cityid");
        Toolbar toolbar = findViewById(R.id.toolbar);
        setSupportActionBar(toolbar);
       getSupportActionBar().setDisplayHomeAsUpEnabled(true);
        mQueue = VolleySingleton.getInstance(this).getRequestQueue();
        lLayout = new GridLayoutManager(Menus_items.this, 2);

        RecyclerView rView = (RecyclerView)findViewById(R.id.recycler_view);
        rView.setHasFixedSize(true);
        rView.setLayoutManager(lLayout);

        rcAdapter = new Itemadapter(Menus_items.this, rowListItem);
        rView.setAdapter(rcAdapter);

        arrayList = new ArrayList<String>();
        mCartList = ShoppingCartHelper.getCart();
        count=mCartList.size ();
//        for (int i=0;i<=count;i++)
//        {
//            Toast.makeText(Menus_items.this, String.valueOf (i), Toast.LENGTH_SHORT).show();
//        }
//        System.out.print (count);


        toolbar.setNavigationOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                CheckItems();

            }
        });
      //  Storeid(adminid);
    }

    private void CheckItems() {
        if(mCartList.size ()>=1)
        {
            TextView no,yes;



            add_item_check=new Dialog (this);
            add_item_check.setContentView(R.layout.add_item_check);
            yes =(TextView) add_item_check.findViewById(R.id.yes);
            no =(TextView) add_item_check.findViewById(R.id.no);
           yes.setOnClickListener (new View.OnClickListener () {
                @Override
                public void onClick(View view) {
                    mCartList.clear ();
                    Intent i=new Intent (Menus_items.this,Resturen_list.class);

                    startActivity (i);
                }
            });
            no.setOnClickListener(new View.OnClickListener() {
                @Override
                public void onClick(View v) {
                    add_item_check.dismiss();
                }
            });

            add_item_check.show ();

        }
        else
        {
            Intent i=new Intent (Menus_items.this,Resturen_list.class);

            startActivity (i);
        }
    }

    private void Storeid(String adminid) {
        SharedPreferences pref = getApplicationContext().getSharedPreferences(Config.ADMIN_ID, 0);
        SharedPreferences.Editor editor = pref.edit();
        editor.putString("ResId", adminid);
        editor.commit();
    }

    @Override
    public void onResume(){
        super.onResume();
        Netconnection();
        //  MyApplication.getInstance().setConnectivityListener(this);
    }
    private void Netconnection() {

//        boolean isConnected = ConnectivityReceiver.isConnected();
//        String message;
//        int color;
//        if (isConnected) {
//            Alllist();
////            message = "Good! Connected to Internet";
////            color = Color.WHITE;
//        } else {
//            dialog.dismiss ();
//            message = "Sorry! Not connected to internet";
//            color = Color.RED;
//            Snackbar snackbar = Snackbar
//                    .make(findViewById(R.id.fab), message, Snackbar.LENGTH_LONG);
//
//            View sbView = snackbar.getView();
//            TextView textView = (TextView) sbView.findViewById(android.support.design.R.id.snackbar_text);
//            textView.setTextColor(color);
//            snackbar.show();
//        }


        if(Validation.isOnline(getApplicationContext())){
            Alllist();
          //  (Menus_items.this).onResume();
        } else
        if(!Validation.isOnline(getApplicationContext())){

            Toast.makeText(Menus_items.this, "Check net connection!", Toast.LENGTH_SHORT).show();
            dialog.dismiss ();
            Intent startMain = new Intent(Intent.ACTION_MAIN);
            startMain.addCategory(Intent.CATEGORY_HOME);
            startMain.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
            startActivity(startMain);
        }
    }

//    public static boolean isConnectingToInternet(Context context)
//    {
//        ConnectivityManager connectivity =
//                (ConnectivityManager) context.getSystemService(
//                        Context.CONNECTIVITY_SERVICE);
//        if (connectivity != null)
//        {
//            NetworkInfo[] info = connectivity.getAllNetworkInfo();
//            if (info != null)
//                for (int i = 0; i < info.length; i++)
//                    if (info[i].getState() == NetworkInfo.State.DISCONNECTED)
//                    {
//                        return true;
//                    }
//        }
//        return false;

    private void Alllist() {
        dialog = new ProgressDialog(Menus_items.this);

        dialog.setMessage("Loading....");
        dialog.setCancelable (false);
        dialog.show();

        SharedPreferences pref = getApplicationContext().getSharedPreferences(Config.ADMIN_ID, 0);
       String ResId = pref.getString("ResId", null);
   //  Log.e(TAG, "Firebase reg id: " + regId);
        String url = API.item_list+ResId;

        StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {
                try{
                    JSONObject jsonObject=new JSONObject(response);
                    JSONArray jsonArray = jsonObject.getJSONArray("Result");
                    rowListItem.clear ();
                    for (int i = 0; i <= jsonArray.length(); i++)
                    {
                        JSONObject jsonObject1 = jsonArray.getJSONObject(i);
                        //Boolean flag=;
                        if(jsonObject1.getBoolean ("Status")==true)
                        {
                            String name=jsonObject1.getString("ItemName");
                            String firmname=jsonObject1.getString("FirmName");
                            // String schoolid=String.valueOf(a);
                            int radminid=jsonObject1.getInt ("AdminId");
                            Double rate=jsonObject1.getDouble ("Rate");
                            Double IGST=jsonObject1.getDouble ("IGST");
                            Double tax=jsonObject1.getDouble ("SGST");
                            Double discount=jsonObject1.getDouble ("DisPercent");
                            String hsn=jsonObject1.getString ("HSNCode");
                            Long itemid=jsonObject1.getLong ("ItemId");
                            byte[] byteArray =  Base64.decode(jsonObject1.getString("ItemPic"), Base64.DEFAULT) ;
                            android.graphics.Bitmap photo = BitmapFactory.decodeByteArray(byteArray,0 , byteArray.length);
                            Itemmodel feeds= new Itemmodel (name,firmname,rate,IGST,tax,discount,hsn,itemid,photo,radminid);

                            rowListItem.add(feeds);

                            rcAdapter.notifyDataSetChanged();
                        }

                    }

                }catch (JSONException e)
                {e.printStackTrace();}
                dialog.dismiss();

//
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                Toast.makeText(Menus_items.this, "Connection error!", Toast.LENGTH_SHORT).show();
                dialog.dismiss();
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

        stringRequest.setRetryPolicy(new RetryPolicy () {
            @Override
            public int getCurrentTimeout() {
                return 50000;
            }

            @Override
            public int getCurrentRetryCount() {
                return 50000;
            }

            @Override
            public void retry(VolleyError error) throws VolleyError {

            }
        });
      //  RequestQueue requestQueue = Volley.newRequestQueue(Menus_items.this);

        // Adding request to request queue
      //  AppController.getInstance().addToRequestQueue(stringRequest);
    mQueue.add(stringRequest);
    }








    @Override
    public boolean onCreateOptionsMenu(Menu menu) {
        getMenuInflater().inflate(R.menu.edu,menu);
        MenuItem item = menu.findItem(R.id.badge);
        MenuItemCompat.setActionView(item, R.layout.badgemenuitem);
        RelativeLayout notifCount = (RelativeLayout)   MenuItemCompat.getActionView(item);

        TextView tv = (TextView) notifCount.findViewById(R.id.actionbar_notifcation_textview);
        tv.setText(String.valueOf (count));
        tv.setOnClickListener (new View.OnClickListener () {
            @Override
            public void onClick(View view) {
                Intent intent=new Intent(Menus_items.this,Cart.class);
                startActivity(intent);
            }
        });
//        int count=mCartList.size ();
//        for (int i=0;i<=count;i++)
//        {
//            Toast.makeText(Menus_items.this, String.valueOf (i), Toast.LENGTH_SHORT).show();
//            tv.setText(String.valueOf (i));
//        }
//        String st = String.valueOf( mCartList.size()+1);



    //   tv.setText(String.valueOf (mCartList.));

        return super.onCreateOptionsMenu(menu);
    }


    @Override
    public boolean onOptionsItemSelected(MenuItem item) {

        int id = item.getItemId();

        if (id==R.id.badge)


        {final Context context = this;

            Intent intent=new Intent(this,Cart.class);


            startActivity(intent);
           // Toast.makeText (Menus_items.this,name,Toast.LENGTH_SHORT);
            return true;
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
                    phone.setError("Please enter the phone no");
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
        Toast.makeText (Menus_items.this,  val,Toast.LENGTH_SHORT).show ();

//
//        String msg="This is your FOOD HUT  OTP - "+val+" Regarding booking.";
//        String url ="http://sms.edulinesoftech.com/sendsms.jsp?user=demoedu&password=demoedu&mobiles="+phone+"&sms="+msg+"&senderid=WEBEDU";
//        StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
//            @Override
//            public void onResponse(String response) {
//                try{
//                    JSONObject jsonObject=new JSONObject(response);
//                    Toast.makeText (Menus_items.this, "success",Toast.LENGTH_SHORT).show ();
//
//
//
//
//                }catch (JSONException e)
//                {e.printStackTrace();}
//                //  progressBar.setVisibility(View.GONE);
//
////
//            }
//        }, new Response.ErrorListener() {
//            @Override
//            public void onErrorResponse(VolleyError error) {
//                Toast.makeText(Menus_items.this, "back to home", Toast.LENGTH_SHORT).show();
//                //   dialog.dismiss();
//            }
//        }
//        )
//        {
//            @Override
//            public Map<String, String> getHeaders() throws AuthFailureError {
//                HashMap<String, String> headers = new HashMap<String, String>();
//
//                headers.put("edulineApiKey", "ad65n562dc5t48i4edc49k93s278e370c59a08t:9k93s278e370c59a08tad65n562dc5t48i4edc4");
//
//                return headers;
//            }
//
//        } ;
//
//        ;
//        RequestQueue requestQueue = Volley.newRequestQueue(Menus_items.this);
//
//
//        requestQueue.add(stringRequest);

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
            Toast.makeText (Menus_items.this,  " Check OTP",Toast.LENGTH_SHORT).show ();
        }

    }

    private void send() {
        Intent intent=new Intent(Menus_items.this,Orderlist.class);
                intent.putExtra ("contact",contact);

                startActivity(intent);
                Toast.makeText (Menus_items.this,contact,Toast.LENGTH_SHORT);
    }




    @Override

    public void onBackPressed() {
        CheckItems();
    }

//    @Override
//    public void onNetworkConnectionChanged(boolean isConnected) {
//        Netconnection ();
//    }
}
