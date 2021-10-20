# Adding the library to the project

You will first of all need to add the library to the project which can be done by navigating to the project folder in a terminal and using the command

`flutter pub add mangadex_library`

This is automatically add the library to your project's pubspec.yaml file.

# Importing the library

After adding the library to your project you will have to import the library to your project with the following code:

`import 'package:mangadex_library/mangadex_library.dart'`

# Logging in

The user token is required to access user related data and to get manga pages which makes it important however not necessary. Search can still be used without logging in.

The login() function is a Future and must be awaited, it returns a Login? class which can be null, if it is null it means there is an error logging in, otherwise it will return the data in the form of a [Login]() class which contains the JWT.