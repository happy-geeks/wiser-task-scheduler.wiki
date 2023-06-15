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

# Configuration with result sets
A configuration that uses result sets to share information between different actions. This example retrieves the IDs of products that are almost out of stock and then sends them via an HTTP Post Request.

```
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <RunScheme>
                <Type>Daily</Type>
                <TimeId>1</TimeId>
                <Hour>00:30:00</Hour>
        </RunScheme>
    </RunSchemes>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>LowStock</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT id
                    FROM products
                    WHERE stock < 10
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>1</TimeId>
            <Order>2</Order>
            <Url>https://test.text/api/order</Url>
            <Method>Post</Method>
            
            <Headers>
                <Header>
                    <Name>Accept</Name>
                    <Value>application/json</Value>
                </Header>
            </Headers>
            
            <Body>
                <ContentType>application/json</ContentType>
                <BodyParts>
                    <BodyPart>
                        <Text>{"Company": "Test company", "Products":</Text>
                    </BodyPart>
                    <BodyPart>
                        <Text>{"Id": [{id}]}</Text>
                        <SingleItem>false</SingleItem>
                        <UseResultSet>LowStock.Results</UseResultSet>
                    </BodyPart>
                    <BodyPart>
                        <Text>}</Text>
                    </BodyPart>
                </Bodyparts>
            </Body>
        </HttpApi>
    </HttpApis>
</Configuration>
```

# Configuration with retrieval of products under categories
A configuration that uses a query to retrieve multi-page information from an API and stores the results in the database. As you can see, the 'order' property determines the order of actions to be performed.

```
<Configuration>
    <ServiceName>Example service</ServiceName>
    <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
    
    <LogSettings>
        <LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
        <RunScheme>
            <Type>Daily</Type>
            <TimeId>1</TimeId>
            <Hour>00:30:00</Hour>
        </RunScheme>
    </RunSchemes>
    
    <Queries>
        <Query>
            <TimeId>1</TimeId>
            <Order>1</Order>
            <ResultSetName>Categories</ResultSetName>
            <Query>
                <![CDATA[
                    SELECT `name`
                    FROM categories
                ]]>
            </Query>
        </Query>
        
        <Query>
            <TimeId>1</TimeId>
            <Order>3</Order>
            <UseResultSet>Products.Results</UseResultSet>
            <Query>
                <![CDATA[
                    INSERT INTO products (id, `name`, price)
                    VALUES([{Body.products[j].id}], [{Body.products[j].name}], [{Body.products[j].price}])
                    ON DUPLICATE KEY UPDATE price = [{Body.products[j].price}]
                ]]>
            </Query>
        </Query>
    </Queries>
    
    <HttpApis>
        <HttpApi>
            <TimeId>1</TimeId>
            <Order>2</TimeId>
            <ResultSetName>Products</ResultSetName>
            <UseResultSet>Categories.Results</UseResultSet>
            <Url><!{CDATA[https://test.test/api/products?category=[{name}]&page=1&pageSize=100]]></Url>
            <Method>Get</Method>
            <SingleRequest>false</SingleRequest>
            <NextUrlProperty>nextPage</NextUrlProperty>
        </HttpApi>
    </HttpApis>
</Configuration>
```

