# Introduction
## What is an LMS?
Universities around the world uses LMS (Learning Management System). The LMS is used to document and administration of e-learning. All LMS uses some kind of component to register students success in an assignment. Due to a system can not always have all the kind of tools necessary that is requested for different kind of assignments there is an officially tool, LTI. 

## What is an LTI?
LTI ( [Learning Tools Interoperability](https://www.imsglobal.org/activity/learning-tools-interoperability)) is an tool to communicate between an LMS and a e-learning system. The principal concept of LTI is to establish a standard way of integrating rich learning applications (often remotely hosted and provided through third-party services) with platforms like learning management systems, portals, learning object repositories, or other educational environments. In LTI these learning applications are called Tools (delivered by Tool Providers) and the LMS, or platforms, are called Tool Consumers.

The basic use case behind the development of the LTI specification is to allow the seamless connection of web-based, externally hosted applications and content, or Tools (from simple communication applications like chat, to domain-specific learning environments for complex subjects like math or science) to platforms that present them to users. In other words, if you have an interactive assessment application or virtual chemistry lab, it can be securely connected to an educational platform in a standard way without having to develop and maintain custom integrations for each platform.

# LTI
## Setup LTI in LMS
How to setup the tool as an external tool in an LMS
### Sakai
With your web browser, connect to "grytvante:8080"

On the top of the page, log in with both user and password: "admin"

Choose the tab for the course to add the tool:
 
Course -> External tools -> Tools Avaliable in System -> "Add LTI 1.1. Tool"                                        
Course -> Edit Tools -> check: External Tools + (Plugin Tools) -> tool1

## LTI setup 

### Setting up tool boilerplate (php)
1. Download the contents of [this directory](https://github.com/sakaiproject/sakai/tree/master/basiclti/basiclti-docs/resources/docs/sakai-api-test)
2. Place the directory in `var/www` (or anywhere other directory served by apache2)
3. Make sure the tool boilerplate may be used by connecting to `http://localhost` in a browser. If no LTI tool-thing can be found, make sure that Apache2 finds and serves `index.php`. (Check user permissions and apache configuration file)

### Setting up open source LTI (spring)
Using [basiclti-util](https://github.com/IMSGlobal/basiclti-util-java) in a maven project will need the dependencies asked in the documentation.


# Setting up Sakai (LMS) 
## Introduction

This guide will show how to create a [Sakai](https://www.sakaiproject.org/) instance and to connect it to an external tool.

## Prerequisites

* Php 5
* Apache2
* Java 8

## Setup

1. [Download Sakai](https://www.sakaiproject.org/download-sakai) (I used version 10.6 for *nix. At the time of writing, Cambro is using 10.5)
2. Extract the file
3. `cd sakai_root/ && ./start_sakai.sh`
4. Wait (between 30 seconds and 10 minutes)
5. In a browser, connect to `http://localhost:8080/portal`

## Configuring [Sakai](https://www.sakaiproject.org/) to allow the tool

1. Log in to [Sakai](https://www.sakaiproject.org/) as an administrator (default user: admin, password: admin)
2. In the Admin workspace, choose "External Tools"
3. Choose `tools available in this system`.
4. Choose `Add lti 1.1 tool`

More info may be found [here](http://longsight.screenstepslive.com/s/sakai_help/m/29674/l/287477-how-do-i-make-an-lti-1-1-tool-available-to-site-owners)

## Adding external tool to a site/course

1. Log in to [Sakai](https://www.sakaiproject.org/) as a site/course administrator (or system administrator)
2. At the site workspace, choose "site info"
3. Add external tool
4. Choose the tool to add
5. If the tool boilerplate has been properly set up, settings can be found at `http://localhost`

## Using the tool

1. Log in to [Sakai](https://www.sakaiproject.org/) as a user allowed to access the tool-enabled site/course.
2. Choose the external tool.
3. Press "launch the tool"
4. Victory



# LTICommunicator (spring, student-capture).
On going.

## setGrade


# Appendix A - First integration 
```
Context Information:

isInstructor() = true
getConsumerKey() = 12345
getUserLKey() = admin
getUserKey() = 12345:admin
getUserID() = 
getUserEmail() = 
getUserShortName() = Sakai
getUserName() = Sakai Administrator
getUserImage() = 
getResourceKey() = 12345:content:7
getResourceID() = 
getResourceTitle() = jw1
getCourseName() = Coolest site on Sakai
getCourseKey() = 12345:1337
getCourseID() = 
getOutcomeSourceDID() = 016005e9691f8556fc0b687551c881304f0f1497d381db1cb83c2b447fc5bb7d:::admin:::content:7
getOutcomeService() = http://localhost:8080/imsblis/service/
Base String:
POST&http%3A%2F%2Flocalhost%2Ftool.php&context_id%3D1337%26context_label%3DCoolest%2520site%2520on%2520Sakai%26context_title%3DCoolest%2520site%2520on%2520Sakai%26context_type%3DCourseSection%26ext_basiclti_submit%3DPress%2520to%2520continue%2520to%2520external%2520tool.%26ext_ims_lis_basic_outcome_url%3Dhttp%253A%252F%252Flocalhost%253A8080%252Fimsblis%252Fservice%252F%26ext_lms%3Dsakai-10.6%26ext_sakai_launch_presentation_css_url_list%3Dhttp%253A%252F%252Flocalhost%253A8080%252Flibrary%252Fskin%252Ftool_base.css%252Chttp%253A%252F%252Flocalhost%253A8080%252Flibrary%252Fskin%252Fneo-default%252Ftool.css%26ext_sakai_role%3Dmaintain%26ext_sakai_server%3Dhttp%253A%252F%252Flocalhost%253A8080%26ext_sakai_serverid%3Dgrytvante%26launch_presentation_css_url%3Dhttp%253A%252F%252Flocalhost%253A8080%252Flibrary%252Fskin%252Ftool_base.css%26launch_presentation_locale%3Den_US%26launch_presentation_return_url%3Dhttp%253A%252F%252Flocalhost%253A8080%252Fimsblis%252Fservice%252Freturn-url%252Fsite%252F1337%26lis_outcome_service_url%3Dhttp%253A%252F%252Flocalhost%253A8080%252Fimsblis%252Fservice%252F%26lis_person_name_family%3DAdministrator%26lis_person_name_full%3DSakai%2520Administrator%26lis_person_name_given%3DSakai%26lis_person_sourcedid%3Dadmin%26lis_result_sourcedid%3D016005e9691f8556fc0b687551c881304f0f1497d381db1cb83c2b447fc5bb7d%253A%253A%253Aadmin%253A%253A%253Acontent%253A7%26lti_message_type%3Dbasic-lti-launch-request%26lti_version%3DLTI-1p0%26oauth_callback%3Dabout%253Ablank%26oauth_consumer_key%3D12345%26oauth_nonce%3D360722755561386%26oauth_signature_method%3DHMAC-SHA1%26oauth_timestamp%3D1461333383%26oauth_version%3D1.0%26resource_link_id%3Dcontent%253A7%26resource_link_title%3Djw1%26roles%3DInstructor%252CAdministrator%252Curn%253Alti%253Ainstrole%253Aims%252Flis%252FAdministrator%252Curn%253Alti%253Asysrole%253Aims%252Flis%252FAdministrator%26tool_consumer_info_product_family_code%3Dsakai%26tool_consumer_info_version%3D10.6%26user_id%3Dadmin

Raw POST Parameters:

context_id=1337 (ASCII)
context_label=Coolest site on Sakai (ASCII)
context_title=Coolest site on Sakai (ASCII)
context_type=CourseSection (ASCII)
ext_basiclti_submit=Press to continue to external tool. (ASCII)
ext_ims_lis_basic_outcome_url=http://localhost:8080/imsblis/service/ (ASCII)
ext_lms=sakai-10.6 (ASCII)
ext_sakai_launch_presentation_css_url_list=http://localhost:8080/library/skin/tool_base.css,http://localhost:8080/library/skin/neo-default/tool.css (ASCII)
ext_sakai_role=maintain (ASCII)
ext_sakai_server=http://localhost:8080 (ASCII)
ext_sakai_serverid=grytvante (ASCII)
launch_presentation_css_url=http://localhost:8080/library/skin/tool_base.css (ASCII)
launch_presentation_locale=en_US (ASCII)
launch_presentation_return_url=http://localhost:8080/imsblis/service/return-url/site/1337 (ASCII)
lis_outcome_service_url=http://localhost:8080/imsblis/service/ (ASCII)
lis_person_name_family=Administrator (ASCII)
lis_person_name_full=Sakai Administrator (ASCII)
lis_person_name_given=Sakai (ASCII)
lis_person_sourcedid=admin (ASCII)
lis_result_sourcedid=016005e9691f8556fc0b687551c881304f0f1497d381db1cb83c2b447fc5bb7d:::admin:::content:7 (ASCII)
lti_message_type=basic-lti-launch-request (ASCII)
lti_version=LTI-1p0 (ASCII)
oauth_callback=about:blank (ASCII)
oauth_consumer_key=12345 (ASCII)
oauth_nonce=360722755561386 (ASCII)
oauth_signature=E3B/Ocq0j7BC4MXPmd/n5I4Cgsw= (ASCII)
oauth_signature_method=HMAC-SHA1 (ASCII)
oauth_timestamp=1461333383 (ASCII)
oauth_version=1.0 (ASCII)
resource_link_id=content:7 (ASCII)
resource_link_title=jw1 (ASCII)
roles=Instructor,Administrator,urn:lti:instrole:ims/lis/Administrator,urn:lti:sysrole:ims/lis/Administrator (ASCII)
tool_consumer_info_product_family_code=sakai (ASCII)
tool_consumer_info_version=10.6 (ASCII)
user_id=admin (ASCII)
```

# Appendix B - Grade Submit 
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
### Post Returns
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
