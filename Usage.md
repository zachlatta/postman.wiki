Postman reads attributes from a CSV file, injects them into provided templates, then mails them through an SMTP server.

### CSV

##### Requirements

Provided CSV files must meet the following requirements:

* Have a header column
* Contain a column with a header that, when lowercased, matches "email". Ex. "Email"
  * Emails to send to will be read from this column.

##### Example

```
Email,Name,Type
arthur@dent.com,Arthur Dent,Human
ford@prefect.com,Ford Prefect,Human
martin@gpp.com,Martin,Robot
trillian@mcmillan.com,Trillian,Human
```

### Templates

* Uses the [Go template package](http://golang.org/pkg/text/template/).
  * All features of the template package are supported (read: conditionals).

##### Basic Example

```
Hello {{.Name}}. How are you doing on this fine day? We just launched our new product!

Best regards,
ACME Corp
```

##### Advanced Example

```
Hello {{.Name}},

{{if .PreviousCustomer}}
I see that you've done business with us before.
{{else}}
Would you be interested in doing business with us?
{{end}}

Best regards,
ACME Corp
```

![Analytics](https://ga-beacon.appspot.com/UA-34529482-6/postman/wiki/usage?pixel)