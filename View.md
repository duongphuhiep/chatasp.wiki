
# Response Controller

https://docs.microsoft.com/en-us/aspnet/core/mvc/controllers/actions  
https://docs.microsoft.com/en-us/aspnet/core/mvc/models/formatting

* `return View("DisplayCustomer", customer);`

* HTTP Status Code: `return BadRequest();`

* Formated Response: `return Json(customer);`

* Content negotiated response: `Ok, Created, CreatedAtRoute or CreatedAtAction`: 
  ```
  return Ok(); 
  return CreatedAtRoute("routename",values,newobject");
  ```

* Redirect: `Redirect, LocalRedirect, RedirectToAction or RedirectToRoute`
  ```
  return RedirectToAction("Complete", new {id = 123});
  ```

![View Type](https://cloud.githubusercontent.com/assets/1638594/21962640/ea669030-db2a-11e6-9f1d-c750a3ec81ff.png)

# View Layout

* Shared/_Layout.cshtml
```csharp
@await Html.PartialAsync("_LoginPartial")
@RenderBody()
@RenderSection("scripts", required: false)
```

* RegisterUser.cshtml
```html
@model RegisterViewModel
@{
    ViewData["Title"] = "Register";
}

<h2>@ViewData["Title"].</h2>

<form asp-controller="Account" asp-action="Register" asp-route-returnurl="@ViewData["ReturnUrl"]" method="post">
    ...
</form>

@section Scripts {
    @{ await Html.RenderPartialAsync("_ValidationScriptsPartial"); }
}
```

* Shared/_ValidationScriptsPartial.cshtml
```html
<environment names="Development">
    <script src="~/lib/jquery-validation/dist/jquery.validate.js"></script>
    <script src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.js"></script>
</environment>
<environment names="Staging,Production">
    <script src="https://ajax.aspnetcdn.com/ajax/jquery.validate/1.15.0/jquery.validate.min.js"
            asp-fallback-src="~/lib/jquery-validation/dist/jquery.validate.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator">
    </script>
    <script src="https://ajax.aspnetcdn.com/ajax/jquery.validation.unobtrusive/3.2.6/jquery.validate.unobtrusive.min.js"
            asp-fallback-src="~/lib/jquery-validation-unobtrusive/jquery.validate.unobtrusive.min.js"
            asp-fallback-test="window.jQuery && window.jQuery.validator && window.jQuery.validator.unobtrusive">
    </script>
</environment>
```