package eduline.avinash.resturent_new;

import android.app.ProgressDialog;
import android.content.Intent;
import android.support.v7.app.ActionBar;
import android.support.v7.app.AppCompatActivity;
import android.os.Bundle;
import android.support.v7.widget.LinearLayoutManager;
import android.support.v7.widget.RecyclerView;
import android.widget.Toast;

import com.android.volley.AuthFailureError;
import com.android.volley.Request;
import com.android.volley.RequestQueue;
import com.android.volley.Response;
import com.android.volley.RetryPolicy;
import com.android.volley.VolleyError;
import com.android.volley.toolbox.StringRequest;

import org.json.JSONArray;
import org.json.JSONException;
import org.json.JSONObject;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

public class AssignOrders extends AppCompatActivity
{
    List<DeliveryBoyDetailModel> CartList=new ArrayList<> ();
    public RecyclerView list;
    String v_id;
    ProgressDialog dialog;
    private RequestQueue mQueue;
    public AssignOrderAdapter mProductAdapter;
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate (savedInstanceState);
        setContentView (R.layout.activity_assign_orders);
        list = (RecyclerView) findViewById(R.id.recycler_view);

        ActionBar actionBar=getSupportActionBar ();
        actionBar.setTitle ("Assign Orders");
        mQueue = VolleySingleton.getInstance(this).getRequestQueue();
        list.setHasFixedSize(true);

        LinearLayoutManager linearLayoutManager = new LinearLayoutManager(this);
        // LinearLayoutManager linearLayoutManager = new LinearLayoutManager(this,LinearLayoutManager.HORIZONTAL,false);
        list.setLayoutManager(linearLayoutManager);

        Intent i=getIntent ();
        v_id=i.getStringExtra ("adminid");
        Assignorder();
        dialog = new ProgressDialog (AssignOrders.this);
        dialog.setMessage("Loading....");
        dialog.show();

    }

    private void Assignorder()
    {
        String  url="http://rajeshwaribsr.edulines.in/api/pos/mobile/deliverystatus/"+v_id;
        StringRequest stringRequest = new StringRequest(Request.Method.GET,url, new Response.Listener<String>() {
            @Override
            public void onResponse(String response) {
                try{
                    JSONObject jsonObject=new JSONObject(response);
                    JSONArray jsonArray = jsonObject.getJSONArray("Result");
                    for (int i = 0; i <= jsonArray.length(); i++)
                    { DeliveryBoyDetailModel model=new DeliveryBoyDetailModel ();
                        JSONObject jsonObject1 = jsonArray.getJSONObject(i);

                        model.setName(jsonObject1.getString ("BillNo"));

//                        String[] d;
//                        d=jsonObject1.getString ("rajeshwaribsr.edulines.in").split ("T");
//                        String start=d[0];
                        model.setPassword(jsonObject1.getString ("StartDate"));
                        model.setAddress (jsonObject1.getString ("Address"));

//                        String[] c;
//                        c=jsonObject1.getString ("DeliveryDate").split ("T");
//                        String end=c[0];
                        String deliverytime=jsonObject1.getString ("DeliveryDate");
//                              if(jsonObject1.has ("DeliveryDate"))
//                              {
//                                  if (jsonObject.isNull("DeliveryDate"))
//                                  {
//                                      String value = "On the way..";
//                                      model.setDeliverytime (value);
//                                  }
//                              }
                        if(deliverytime.equals ("null"))
                        {
                            model.setDeliverytime ("On the way");
                        }
                        else
                        {
                            model.setDeliverytime (deliverytime);
                        }

                        model.setId (jsonObject1.getString ("DeliveryBoy"));
                        model.setContact (jsonObject1.getString ("DelMobile"));
                        CartList.add(model);
                        mProductAdapter=new AssignOrderAdapter (CartList,getApplicationContext ());
                        list.setAdapter (mProductAdapter);
                    }

                }catch (JSONException e)
                {e.printStackTrace();}
                dialog.dismiss();

//
            }
        }, new Response.ErrorListener() {
            @Override
            public void onErrorResponse(VolleyError error) {
                Toast.makeText(AssignOrders.this, "back to home", Toast.LENGTH_SHORT).show();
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
        //  RequestQueue requestQueue = Volley.newRequestQueue(Orderlist.this);
        mQueue.add(stringRequest);

    }
}

