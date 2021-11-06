# Adding the library to the project

You will first of all need to add the library to the project which can be done by navigating to the project folder in a terminal and using the command

`flutter pub add mangadex_library`

This is automatically add the library to your project's pubspec.yaml file.

# Importing the library

After adding the library to your project you will have to import the library to your project with the following code:

```dart
import 'package:mangadex_library/mangadex_library.dart'
```

# Logging in

The user token is required to access user related data and to get manga pages which makes it important however not necessary. Search can still be used without logging in.

The login() function is a Future and must be awaited, it returns a Login? class which can be null, if it is null it means there is an error logging in, otherwise it will return the data in the form of a [Login]() class which contains the JWT.

The most simplest way to get use the login function would be the the following:
```dart
var loginData = await login(USERNAME, PASSWORD);
```
where both USERNAME and PASSWORD are mandatory String values.

However, there are chances of an error here if the connection fails or the credentials are incorrect. Therefore it is recommended to enclose the function (and all other that are to be used) in a try catch clause.

```dart
try{
  var loginData = await login(USERNAME, PASSWORD);
  //TODO: Add required logic here
} catch(e){
  //TODO: Handle error
}
```

## A glimpse at the login() function

If we look at the login() function's code, the function (and all the other ones too) are separated into two different functions, loginResponse() and login() it is done for users who only need the http response of the login function request rather than the parsed JSON returned by the login function.

the loginResponse is written as follows:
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