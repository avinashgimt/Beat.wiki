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