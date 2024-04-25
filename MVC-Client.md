#### How to setup

Need this codes to be setup on the Program.cs

```C#

builder.Services.AddHttpClient(); //registers HttpClient so that it can be injected in the HomeController

builder.Services.AddDistributedMemoryCache(); //for caching in session (optional)

//add services required to setup and use session
builder.Services.AddSession(options =>
{
    options.Cookie.HttpOnly = true;
    options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
    options.IdleTimeout = TimeSpan.FromMinutes(30);
}); 

app.UseSession(); //
```