package eduline.avinash.resturent_new;

import android.content.Context;
import android.content.SharedPreferences;

/**
 * Created by Avinash on 30-11-2017.
 */

public class DemoModel {


    Context context;
    SharedPreferences sharedPreferences;

    public String getStatus() {
        return Status;
    }

    public void setStatus(String status) {
        Status = status;
    }

    public String getMessage() {
//Message=sharedPreferences.getString("message","");
        return Message;
    }

    public void setMessage(String message) {
        Message = message;
      //  sharedPreferences.edit().putString("message",message).commit();
    }

    public String get$id() {
        return $id;
    }

    public void set$id(String $id) {
        this.$id = $id;
    }

    private String Status;

    private String Message;

    private String $id;


}
