# mail-sympa

`mail-sympa` provides a Ruby interface to the Sympa mailing list server's SOAP API.
These pages describe the 1.3.0 source tree, which uses Savon 2.x and Nokogiri.

## Install and connect

```sh
gem install mail-sympa
```

```ruby
require 'mail/sympa' # 'mail-sympa' is also supported

sympa = Mail::Sympa.new('https://lists.example.org/sympasoap')
sympa.login('owner@example.org', 'your-password')

sympa.complex_lists.each do |list|
  puts "#{list[:list_address]}: #{list[:subject]}"
end

sympa.add('reader@example.org', 'announcements', 'Example Reader')
```

Use the SOAP endpoint configured by your Sympa administrator. The default
namespace is `urn:sympasoap`. Server authorization policies still apply to each
operation; logging in does not grant administrative privileges.

## Documentation

* [API reference](API-Reference): methods, aliases, return values, and migration from 1.2.0.
* [Testing](Testing): the disposable Docker environment with real Sympa and the RSpec suite.
* [Maintainer guide](Maintainer-Guide): building, signing, certificate maintenance, and release notes.

The [README](https://github.com/djberg96/mail-sympa/blob/main/README.md) is the
repository's main usage and testing guide. See the
[changelog](https://github.com/djberg96/mail-sympa/blob/main/CHANGES.md) for release
history and the [source](https://github.com/djberg96/mail-sympa) for implementation.

The integration environment verifies SOAP operations against Sympa 6.2.70 using
Ruby 3.3, Apache/FastCGI, and SQLite. It does not test SMTP delivery or every
production deployment. See [Testing](Testing) for the exact scope.

## Project information

* License: Artistic-2.0.
* [Issues](https://github.com/djberg96/mail-sympa/issues).
* [Sympa SOAP/HTTP API](https://www.sympa.community/manual/customize/soap-api.html).
