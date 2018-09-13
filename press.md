ByteArrayOutputStream stream = new ByteArrayOutputStream();
        feeds.getPhoto ().compress(Bitmap.CompressFormat.JPEG, 5, stream);
        final byte[] byteArray = stream.toByteArray();



   byte[] byteArray = getIntent().getByteArrayExtra("img");
        Bitmap bmp = BitmapFactory.decodeByteArray(byteArray, 0, byteArray.length);




  Intent startMain = new Intent(Intent.ACTION_MAIN);
        startMain.addCategory(Intent.CATEGORY_HOME);
        startMain.setFlags(Intent.FLAG_ACTIVITY_NEW_TASK);
        startActivity(startMain);


    public static List<Product> getCart() {

        if(cart == null) {

            cart = new ArrayList<> ();
            count++;
        }

        return cart;
    }

}



   package eduline.avinash.resturent_new;

/**
 * Created by Avinash on 19-07-2018.
 */
import android.content.Context;

import com.android.volley.Cache;
import com.android.volley.RequestQueue;
import com.android.volley.toolbox.DiskBasedCache;
import com.android.volley.toolbox.Volley;
public class VolleySingleton
{

    private static VolleySingleton mInstance;
    private RequestQueue mRequestQueue;

    private VolleySingleton(Context context) {
        mRequestQueue = Volley.newRequestQueue(context.getApplicationContext());
    }

    public static synchronized VolleySingleton getInstance(Context context) {
        if (mInstance == null) {
            mInstance = new VolleySingleton(context);
        }

        return mInstance;
    }

    public RequestQueue getRequestQueue() {
        return mRequestQueue;
    }
}
