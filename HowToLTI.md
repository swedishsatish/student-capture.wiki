# Setup LTI in sakai
How to set up the tool as external
## Sakai
Course -> External tools -> Tools Avaliable in System -> "Add LTI 1.1. Tool".
Course -> Edit Tools -> check: External Tools + (Plugin Tools) -> tool1

## LTI setup 

## LTI and LMS configuration


# Grade Submit 
### WE SENT 
_sourcedId_ in  is the user that will be graded.

result -> resultScore -> textString - is the result that will be sent.
 
```
------------ WE SENT ------------
POST Used: Socket
HTTP Response Code: 
http://localhost:8080/imsblis/service/


<?xml version = "1.0" encoding = "UTF-8"?>
<imsx_POXEnvelopeRequest xmlns = "http://www.imsglobal.org/services/ltiv1p1/xsd/imsoms_v1p0">
  <imsx_POXHeader>
    <imsx_POXRequestHeaderInfo>
      <imsx_version>V1.0</imsx_version>
      <imsx_messageIdentifier>571a315c2131f</imsx_messageIdentifier>
    </imsx_POXRequestHeaderInfo>
  </imsx_POXHeader>
  <imsx_POXBody>
    <replaceResultRequest>
      <resultRecord>
        <sourcedGUID>
          <sourcedId>016005e9691f8556fc0b687551c881304f0f1497d381db1cb83c2b447fc5bb7d:::admin:::content:7</sourcedId>
        </sourcedGUID>
        <result>
          <resultScore>
            <language>en-us</language>
            <textString>1</textString>
          </resultScore>
        </result>
      </resultRecord>
    </replaceResultRequest>
  </imsx_POXBody>
</imsx_POXEnvelopeRequest>

Base String:
POST&http%3A%2F%2Flocalhost%3A8080%2Fimsblis%2Fservice%2F&oauth_body_hash%3DkJy7qg1OeB%252FNg%252BptGCIOvV4oG7s%253D%26oauth_consumer_key%3D12345%26oauth_nonce%3D2369cc7b2c1a30aea9f1b5caa4bd6e4f%26oauth_signature_method%3DHMAC-SHA1%26oauth_timestamp%3D1461334364%26oauth_version%3D1.0



```
## Post Returns
```

------------ POST RETURNS ------------
<?xml version="1.0" encoding="UTF-8"?>
<imsx_POXEnvelopeResponse xmlns = "http://www.imsglobal.org/services/ltiv1p1/xsd/imsoms_v1p0">
  <imsx_POXHeader>
    <imsx_POXResponseHeaderInfo>
      <imsx_version>V1.0</imsx_version>
      <imsx_messageIdentifier>1461334364148</imsx_messageIdentifier>
      <imsx_statusInfo>
        <imsx_codeMajor>success</imsx_codeMajor>
        <imsx_severity>status</imsx_severity>
        <imsx_description>Result replaced</imsx_description>
        <imsx_messageRefIdentifier>571a315c2131f</imsx_messageRefIdentifier>
        <imsx_operationRefIdentifier>replaceResultRequest</imsx_operationRefIdentifier>
      </imsx_statusInfo>
    </imsx_POXResponseHeaderInfo>
  </imsx_POXHeader>
  <imsx_POXBody>
<replaceResultResponse/>
  </imsx_POXBody>
</imsx_POXEnvelopeResponse>

Service Url:
http://localhost:8080/imsblis/service/

POST Used: Socket
http://localhost:8080/imsblis/service/


Array
(
    [imsx_codeMajor] => success
    [imsx_severity] => status
    [imsx_description] => Result replaced
    [imsx_messageIdentifier] => 1461334364148
    [response] => replaceResultResponse
)

```