## Some General Assumptions
The base version of the app makes the assumption that localizable database data has been organized in the following way. Each base content table has a correcsponding "Localized" table which only holds localized string data and a culture code identifier. See below for the example schema we'll be using to demonstrate how to use the application.

Simple Db Schema Design

Lets assume we have a Products table which contains two localizable fields.
