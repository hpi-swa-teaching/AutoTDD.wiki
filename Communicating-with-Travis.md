## Install Dependencies
~~~
 (Installer ss project: 'WebClient') install: 'WebClient-Core'; install: 'WebClient-Tests'. 
 (Installer ss) project: 'SqueakSSL'; install: 'SqueakSSL-Core'; install: 'SqueakSSL-Tests'.
~~~

##Sample Request
~~~
|response body|
response := WebClient new httpGet: 'https://api.travis-ci.org/repos/SWTI2014/SWTI2014-Project-05/builds' do:[:req|
    req headerAt: 'User-Agent' put: 'Squeak'.
    req addHeader: 'Accept' value: 'application/vnd.travis-ci.2+json'.
    req addHeader: 'Authorization' value: 'token "NJQPk0wQCKJ2VZSYHGvhXA"'.
  ].
body := response content.
Transcript show: body
~~~