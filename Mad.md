package eduline.avinash.resturent_new;

import android.content.Context;
import android.support.v7.widget.RecyclerView;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.ImageView;
import android.widget.LinearLayout;
import android.widget.TextView;

import java.util.List;

/**
 * Created by Avinash on 30-08-2018.
 */

public class AssignOrderAdapter extends RecyclerView.Adapter<AssignOrderAdapter .RecyclerViewHolders>  {
    private Context context;
    List<DeliveryBoyDetailModel> item;
    public AssignOrderAdapter(List<DeliveryBoyDetailModel> item, Context context) {
        this.item = item;
        this.context = context;

    }

    @Override
    public RecyclerViewHolders onCreateViewHolder(ViewGroup parent, int viewType) {
        View layoutview= LayoutInflater.from (parent.getContext ()).inflate (R.layout.assign_order,parent, false);
        return new RecyclerViewHolders (layoutview);
    }

    @Override
    public void onBindViewHolder(AssignOrderAdapter.RecyclerViewHolders holder, int position) {
        DeliveryBoyDetailModel model = item.get (position);
        holder.name.setText (model.getName());
        holder.delivery_timing.setText (model.getDeliverytime());
        holder.contact.setText (model.getContact ());
        holder.address.setText (model.getAddress());
        holder.userid.setText (model.getId ());
        holder.password.setText (model.getPassword ());
    }

    @Override
    public int getItemCount() {
        return  item.size ();
    }
    class RecyclerViewHolders extends RecyclerView.ViewHolder implements View.OnClickListener {
        TextView name, contact,address,userid,password,delivery_timing;


        public RecyclerViewHolders(View itemView)
        {
            super (itemView);
            userid=(TextView) itemView.findViewById (R.id.delivery_name);
            delivery_timing=(TextView) itemView.findViewById (R.id.delivery_timing);
            name = (TextView) itemView.findViewById (R.id.billno);
            address = (TextView) itemView.findViewById (R.id.address);
            password = (TextView) itemView.findViewById (R.id.timing);
            contact = (TextView) itemView.findViewById (R.id.contact);
        }

        @Override
        public void onClick(View view) {

        }
    }
}
