注册用户的时候，需要从客户端发送用户名/密码到服务器，存储到服务器；
在android的jar包有org，使用apache；
步骤：
1.创建一个httpclient;
2.创建一个httppost；
3.创建url；
4.创建一个列表list：
       List<NameValuePair> params=new ArrayList<NameValuePair>();
       params.add(new BasicNameValuePair("username",usernameString));
       params.add(new BasicNameValuePair("password",usernameString));
       httpPost.setEntity(new UrlEncodedFormEntity(params));
       HttpRespose httprespose=httpClient.execute(httppost);
       log.e("tag","code:"+httpresponse.getsta;
5.后台，取值；
从request中getparameter；
