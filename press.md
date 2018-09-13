ByteArrayOutputStream stream = new ByteArrayOutputStream();
        feeds.getPhoto ().compress(Bitmap.CompressFormat.JPEG, 5, stream);
        final byte[] byteArray = stream.toByteArray();



   byte[] byteArray = getIntent().getByteArrayExtra("img");
        Bitmap bmp = BitmapFactory.decodeByteArray(byteArray, 0, byteArray.length);