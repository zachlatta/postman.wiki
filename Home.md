Postman is a command-line utility for batch-sending email. Welcome to the Postman wiki.

#### Features

* Fast, templated, bulk emails
* Reads template attributes from CSV
* Works with any SMTP server

### Installation

    $ go get github.com/zachlatta/postman

### Usage

    $ postman [flags]

#### Example

```
$ postman -html template.html -text template.txt -csv recipients.csv \
    -sender "Zaphod Beeblebrox <zaphod@beeblebrox.com>" \
    -subject "Hello, World!" -server smtp.beeblebrox.com -port 587 \
    -user zaphod -password Betelgeuse123
```

template.html:

```
<h1>Hello, {{.Name}}! You are a {{.Type}}</h1>
```

template.txt:

```
Hello, {{.Name}}! You are a {{.Type}}.
```

recipients.csv:

```
Email,Name,Type
arthur@dent.com,Arthur Dent,Human
ford@prefect.com,Ford Prefect,Human
martin@gpp.com,Martin,Robot
trillian@mcmillan.com,Trillian,Human
```