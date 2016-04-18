# Google Summer of Code 2016 - GNU Wget Ideas Page

## HTTP Public Key Pinning for Wget2 ##

HTTP Public Key Pinning (HPKP) is a HTTPS security measurement which is able to immediately detect a change of the servers cert chain. It is specified in [RFC 7469](https://tools.ietf.org/html/rfc7469).

Wget2 should automatically update and maintain a plain text database (e.g. ~/.wget-hpkp) for the pinned keys (hostname, hashes, etc). New entries are added automatically on the first successful/validated contact to a server (TOFU - Trust on First Use). New command line options are needed, e.g --hpkp to switch HPKP on and off, --hpkp-file to specify a database file (with e.g. ~/.wget-hpkp as default), --hpkp-hash to specify the hash(es) (or a file with hashes) directly.

Links
  * [Starting Point](https://en.wikipedia.org/wiki/HTTP_Public_Key_Pinning)
  * [RFC 7469](https://tools.ietf.org/html/rfc7469)
