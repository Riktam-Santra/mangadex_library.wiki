# Adding the library to the project

You will first of all need to add the library to your project which can be done by navigating to the project folder in a terminal and using the command

`flutter pub add mangadex_library`

This automatically adds the library to your project's pubspec.yaml file as a dependency.

# Importing the library

After adding the library to your project, you will have to import the library to your project with the following code:

```dart
import 'package:mangadex_library/mangadex_library.dart'
```

# Logging in

The user token is required to access user related data and to get manga pages which makes it important however not necessary. Search can still be used without logging in.

The login() function is a Future and must be awaited, it returns a Login? class which can be null, if it is null it means there is an error logging in, otherwise it will return the data in the form of a [Login]() class which contains the JWT.

The most simplest way to use the login function would be the the following:
```dart
var loginData = await login(USERNAME, PASSWORD);
```
where both USERNAME and PASSWORD are mandatory String values. 

## A glimpse at the login() function

If we look at the login() function's code, the function (and all the other ones too) are separated into two different functions, loginResponse() and login() it is done for users who only need the http response of the login function request rather than the parsed JSON returned by the login function.

the loginResponse() function is written as follows:
```dart
Future<http.Response> loginResponse(String username, String password) async {
  var unencodedPath = '/auth/login';
  var response = await http.post(
    Uri.https(authority, unencodedPath),
    headers: {'content-type': 'application/json'},
    body: jsonEncode(
      {'username': '$username', 'password': '$password'},
    ),
  );
  return response;
}
``` 
Note how the function returns a http response rather than the parsed Login class.

Now, the login() function uses the loginResponse() function and returns a Login? class instance by the following code:
```dart
Future<Login?> login(String username, String password) async {
  var response = await loginResponse(username, password);
  var headers = response.headers;
  if (headers['x-ratelimit-remaining'] == '0') {
    print('Rate Limit Exceeded.');
  } else {
    return Login.fromJson(jsonDecode(response.body));
  }
}
```

# Accessing the token from the login data

Accessing the token after you get the login data is pretty simple, the token can be extracted from the loginData variable we stored the data in above with the following:

```dart
 var result = loginData!.result; //Gives the result of the request (Whether we successfully got the data or there was an error)
                                 //it can have two values, 'Ok' or 'Error'
 var sessionToken = loginData!.token.session; //Gives the session token of the user (This is the most important and confidential piece of information)
 var refreshToken = loginData!.token.refresh; //Gives the refresh token used to refresh the session token (Which is necessary to do ever 15 minutes)
```
Note the use of the null check (!) here which specifies that we don't want the loginData to be null, if it is null, a null error occurs.