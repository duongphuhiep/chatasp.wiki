# Usage in `chatasp`

1) configure a `AuthenticationScheme` which says that we'll use Cookies to store Auth info, and that the cookies will expired in 2 minutes

```C#
// Add external authentication middleware below. To configure them please see https://go.microsoft.com/fwlink/?LinkID=532715
app.UseCookieAuthentication(new CookieAuthenticationOptions()
{
    AuthenticationScheme = Global.AUTH_USER_COOKIE,
    LoginPath = new PathString("/Account/Login/"),
    AccessDeniedPath = new PathString("/Account/Forbidden/"),
    AutomaticAuthenticate = true,
    AutomaticChallenge = true,
    ExpireTimeSpan = TimeSpan.FromMinutes(2)
});
```

2) to login: create the claim and use the `this.HttpContext` of the controller to store it in the right cookies
```C#
public async void Login(string email, string hashedPassword)
{
	var authUser = await _userStore.Authenticate(email, hashedPassword);
	if (authUser == null)
	{
		return;
	}
	var principal = createClaims(authUser.Email, authUser.NickName);
	await HttpContext.Authentication.SignInAsync(Global.AUTH_USER_COOKIE, principal);
}

private static ClaimsPrincipal createClaims(string email, string nickName)
{
	var id = new ClaimsIdentity();
	id.AddClaims(new List<Claim>
	{
		new Claim(nameof(User.Email), email),
		new Claim(nameof(User.NickName), nickName)
	});
	return new ClaimsPrincipal(id);
}
```

3) to logout: simply do `await HttpContext.Authentication.SignOutAsync(Global.AUTH_USER_COOKIE);`
```C#
public async Task<IActionResult> Logout()
{
    await HttpContext.Authentication.SignOutAsync(Global.AUTH_USER_COOKIE);
    return RedirectToAction("Index", "Home", new {bye=true});
}
```

4) Create a new policy `LOGGED_USER` which required the Claim on both `Email` and `NickName`
```C#
services.AddAuthorization(options =>
{
    options.AddPolicy(Global.LOGGED_USER,
        policy => policy.RequireClaim(nameof(User.Email))
            .RequireClaim(nameof(User.NickName)));
});
```

5) Annotate the controller methods which need to be protected with the `LOGGED_USER` policy
```C#
[Authorize(Policy = nameof(Global.LOGGED_USER))]
public string SeeUserSecret()
{
    var principal = this.User; //await HttpContext.Authentication.AuthenticateAsync(Global.AUTH_USER_COOKIE);
    var email = principal?.FindFirst("Email")?.Value; //replace the magic string by nameof(Dal.Models.User.Email)
    return GetUserSecret(email);
}
```

# [Claims-based authentication](http://andrewlock.net/introduction-to-authentication-with-asp-net-core/)

You are taking a flight. First you will be asked at the booking desk to prove the claims you make about your FirstName and LastName etc. Luckily, you remembered your passport, which is an identity that verifies those claims, so you receive your boarding pass and you're on your way to the next step.

At security you are asked to prove the claim that you are booked on to a flight. This time you need the other form of identity you are carrying, the boarding pass, which has the FlightNumber claim, so you are allowed to continue on your way.

Finally, once you are through security, you make your way to the VIP lounge, and are asked to prove your VIP status with the VIP Number claim. This could be in the form of a VIP card, which would be another form of identity and would verify the claim requested. If you did not have a card, you could not present the requested claim, you would be denied access, and so would be asked to leave and stop making a scene.

![](http://andrewlock.net/content/images/2016/08/Untitled.png)

* An `Identity` (= Passport, Driver License, Google..) might have many `Claims` (Passport number, Firstname, Lastname)
```csharp
public class ClaimsIdentity: IIdentity  
{
    public string AuthenticationType { get; }
    public bool IsAuthenticated { get; }
    public IEnumerable<Claim> Claims { get; }

    public Claim FindFirst(string type) { /*...*/ }
    public Claim HasClaim(string type, string value) { /*...*/ }
}
```
* A `Principal` (= a User) might have many `Identity`
```csharp
public class ClaimsPrincipal :IPrincipal  
{
    public IIdentity Identity { get; }
    public IEnumerable<ClaimsIdentity> Identities { get; }
    public IEnumerable<Claim> Claims { get; }

    public bool IsInRole(string role) { /*...*/ }
    public Claim FindFirst(string type) { /*...*/ }
    public Claim HasClaim(string type, string value) { /*...*/ }
}
```
* The Role-based authentication is obsolete. But it is still present in code for backward compatibility

Multiple identities and claims could be used for securing different parts of your application, just as they were at the airport. For example, you may login with a username and password, and be granted a set of claims based on the identity associated with that, which allows you to browse the site. But say you have a particularly sensitive section in your app, that you want to secure further. This could require that you present an additional identity, with additional associated claims, for example by using two factor authentication, or requiring you to re-enter your password. That would allow the current principle to have multiple identities, and to assume the claims of all the provided identities.


# [Bearer Token Authentication - Offline Token Validation](https://blogs.msdn.microsoft.com/webdev/2016/10/27/bearer-token-authentication-in-asp-net-core/)

![](https://msdnshared.blob.core.windows.net/media/2016/10/authentication-architecture.png)

The customer has a local server with business information which will need to be accessed and updated periodically by client devices. Rather than store user names and hashed passwords locally, the customer prefers to use a common authentication micro-service which is hosted in Azure and used in many scenarios beyond just this specific one. This particular scenario is interesting, though, because the connection between the customer’s location (where the server and clients reside) and the internet is not reliable. Therefore, they would like a user to be able to authenticate at some point in the morning when the connection is up and have a token that will be valid throughout that user’s work shift. The local server, therefore, needs to be able to validate the token without access to the Azure authentication service.

This local validation is easily accomplished with JSON Web Token (JWT). A JWT token typically contains a body with information about the authenticated user (subject identifier, claims, etc.), the issuer of the token, the audience (recipient) the token is intended for, and an expiration time (after which the token is invalid). The token also contains a cryptographic signature as detailed in RFC 7518. This signature is generated by a private key known only to the authentication server, but can be validated by anyone in possession of the corresponding public key. One JWT validation work flow (used by AD and some identity providers) involves requesting the public key from the issuing server and using it to validate the token’s signature. In our offline scenario, though, the local server can be prepared with the necessary public key ahead of time. The challenge with this architecture is that the local server will need to be given an updated public key anytime the private key used by the cloud service changes, but this inconvenience means that no internet connection is needed at the time the JWT tokens are validated.

# Authorization
A mess of **vocabulary**
* Policy
* User <- Identity <- Claim
* Role
* Permission
* Requirement

https://solliance.net/products/policyserver
Policy hierarchy  
IDENTITY != PERMISSIONS  
IDENTITY + PERMISSIONS == AUTHORIZATION  
 * Role-based authorization
 * Permission-based authorization

.NetCore support also
 * Claims-based authorization
 * Resource-based authorization
 * View-based authorization
 * Policy-based authorization (in .NetCore: Policy = list of requirement)