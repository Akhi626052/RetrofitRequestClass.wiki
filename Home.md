Welcome to the RetrofitRequestClass wiki!
public class RetrofitRequest {


    public static Retrofit retrofit = null;

    public static Retrofit getRetrofit() {


        OkHttpClient client = new OkHttpClient.Builder().addInterceptor(new Interceptor() {
            @Override
            public Response intercept(Chain chain) throws IOException {
                Request newRequest  = chain.request().newBuilder()
                        .addHeader("Authorization", "Bearer " + "6|QXxfsJsdE0A8N7RG7bcAULq3LVWde814CK1ieLKG")
                        .build();
                return chain.proceed(newRequest);

            }
        }).build();



        if (retrofit == null) {
            retrofit = new retrofit2.Retrofit.Builder()
                    .client(client)
                    .baseUrl("http://odeguard.com/demo/lawyer/public/api/customer/")
                    .addConverterFactory(ScalarsConverterFactory.create())
                    .addConverterFactory(GsonConverterFactory.create())
                    .build();
        }
        return retrofit;

    }
