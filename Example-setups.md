# Base configuration
The basic construction of a configuration. In this example, two runschemes are present with the first running every hour and the second running every Monday.

``` 
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>

    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Continuous</Type>
            <TimeId>1</TimeId>
            <Delay>01:00:00</Delay>
        </RunScheme>
        <RunScheme>
            <Type>Weekly</Type>
            <TimeId>2</TimeId>
            <DayOfWeek>1</DayOfWeek>
            <Hour>02:30:00</Hour>
        </RunScheme>
    </RunSchemes>

    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <Query>
                <![CDATA[
                    INSERT INTO _wts_tests (information)
                    VALUES ((SELECT CONCAT('The WTS ran its hourly runscheme at: ', (SELECT NOW()))))
                ]]>
            </Query>
        </Query>
        
        <Query>
            <TimeId>2</TimeId>
            <Order>2</Order>
            <Query>
                <![CDATA[
                    INSERT INTO _wts_tests (information)
                    VALUES ((SELECT CONCAT('The WTS ran its weekly runscheme at: ', (SELECT NOW()))))
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>2</TimeId>
            <Order>1</Order>
            <Url>https://test.test/api/test</Url>
            <Method>Get</Method>
        </HttpApi>
    </HttpApis>
</Configuration>
```