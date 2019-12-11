## Installation

Add this line to your application's Gemfile:

```ruby
gem 'coda_docs'
```

And then execute:

    $ bundle

Or install it yourself as:

    $ gem install coda_docs

## Usage

The library needs to be configured with your account's secret key which is available in your [Coda Docs Dashboard](https://coda.io/account). You can set the required key with the `CODA_DOCS_API_KEY` environment variable

```ruby
CODA_DOCS_API_KEY=my_secret_key

# New Coda Docs Client
client = CodaDocs::Client.new
```
 or by instantiating a new client with your secret key.

```ruby
require "coda_docs"

# New Coda Docs Client
client = CodaDocs::Client.new(my_secret_key)
```

Except otherwise stated, all parameters to entity methods are `String` type. E.g

```
client.rows.all(doc_id: 'doc_id', table_id: 'table_id')
```