    public  void onSharedPreferences(){

        svAdShrPre_bt.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                SharedPreferences sharedPreferences = getSharedPreferences("MySharedPref",MODE_PRIVATE);
                SharedPreferences.Editor myEdit = sharedPreferences.edit();
                // myEdit.putString("name","Shekhar");
                myEdit.putString("name",name_id.getText().toString());
                myEdit.putString("address",Address_id.getText().toString());
                myEdit.putString("mobilesNum", mobiles_id.getText().toString());
                myEdit.putString("country",spinnerdr.getSelectedItem().toString());
                myEdit.putString("state",state_spinner.getSelectedItem().toString());
                myEdit.putString("city",city_spinner.getSelectedItem().toString());

                // Toast.makeText(AddNewAddress.this,mobiles_id.getText().toString(), Toast.LENGTH_SHORT).show();
                // myEdit.remove("name");
                // myEdit.clear();
                // myEdit.apply();
                myEdit.commit();
                Intent intent = new Intent(MainActivity.this,SaveAdSharePreference.class);
                startActivity(intent);
            }
        });
    }

###################################second activity


        SharedPreferences sh = getSharedPreferences("MySharedPref", MODE_PRIVATE);
        // Toast.makeText(this, ""+sh.getString(""), Toast.LENGTH_SHORT).show();
        // Toast.makeText(this, "" + sh.getString("name", ""), Toast.LENGTH_SHORT).show();
        // Toast.makeText(this, ""+sh.getString("address", ""), Toast.LENGTH_SHORT).show();

        String s1 = sh.getString("name", "").toString();
        String s2 = sh.getString("address", "").toString();
        String s3 = sh.getString("mobilesNum", "").toString();
        String s4 = sh.getString("country", "").toString();
        String s5 = sh.getString("state", "").toString();
        String s6 = sh.getString("city", "").toString();

        //  String l1 = sh.getString("itemName","").toString();

        Gson gson = new Gson();
        // String jsonText = listShr.getString("itemName", null);
        // String[] text = gson.fromJson(jsonText, String[].class);

        nameShr.setText(s1);
        AddressShr.setText(s2);
        MobileShr.setText(s3);
        CountryNaShr.setText(s4);
        stateShr.setText(s5);
        cityShr.setText(s6);
################################################

   @GET("apiForOTP")
    @Headers({"Accept: application/json","Content-Type: application/json"})

    Call<ValidationResponse> ValidOtp(@Query("mobile") String mobile);

    @POST("signup")
    @Headers({"Accept: application/json","Content-Type: application/json"})
    Call<SetPasscodeResponse> Signup(@Body JsonObject jsonObject);
