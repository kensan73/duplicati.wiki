This is the url from the sample docs:

https://www.mediafire.com/api/1.3/user/get_session_token.php?email=some_email@domain.com&password=123456&application_id=9999&signature=0123456789012345678901234567890123456789&token_version=2

returned back (via postman):
    <?xml version="1.0" encoding="UTF-8"?>
    <response>
        <action>user/get_session_token</action>
        <message>Unknown or invalid Application ID</message>
        <error>109</error>
        <result>Error</result>
        <current_api_version>1.3</current_api_version>
    </response>

good response:
    <response>
        <action>user/get_session_token</action>
               <session_token>01234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789012345678901234567890123456789

        </session_token>
        <secret_key>9316931</secret_key>
        <time>1359061000.8125</time>
        <result>Success</result>
        <current_api_version>1.0</current_api_version>
    </response>