# Use the API
To use the api, you just have to import it:
`from fewerai import API`
Then create the api instance:
`api = API("YOUR USERNAME", "YOUR PASSWORD")`
Generate a text from a string:
`print(api.generate("a string"))`
Note: it will generate a message in French. You can use a translation api to solve this problem.