# Introduction
The actions in the WTS are de actual returning activity's that will run during the setup RunScheme's. In this document all the different types of actions are described including their setup.

# Executing Queries on a MySQL database
The `queries` tag describe the queries to be executed on the database. For developers: the queries are loaded into the `QueryModel`.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Specific properties of query object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Query | yes | Null | The query to be executed.  If values from a 'resultset' are used in the query, the parameters are replaced. The query is executed for each row in the 'resultset' except if all parameters are a set.<br><br>See chapter 'Result sets' for more information.<br><br>**Note**: A resultset is handled securely within queries using parameters. A parameter can not be inside quotes. If a parameter must be in text, `CONCAT()` must be used. |
| Timeout | no | 30 | Timeout in seconds for executing the query. |
| CharacterEncoding | no | Default value of CharacterEncoding | The character encoding is applied at the beginning of the action and is used when executing all queries within this action. |
| UseTransaction | no | false | Whether to use a transaction while executing queries within the action.<br><br>**Note:** the transaction is only within this action and not spread across multiple (query) actions. |

## The CharacterEncoding object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| CharacterSet | no | utf8mb4 | The character set to be used. |
| Collation | no | utf8mb4_general_ci | The collation of the character set to be used. |

## Explanation of the result set
| Property name | Explaination |
| ------ | ------ |
| {Kolomnaam} | Each column returned by the `SELECT` statement is stored in the result set. If no rows are returned from the query or if the query is executed row by row, the results are not kept. |

The above fields are stored per line from the database in an array with the key "Results". (See the image on the left) If a query is executed more often, this array itself is also stored in an array per execution, also this key is called "Results" (on the right).

![visual_resultset](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/e0a185c1-128c-40f0-b0da-80baff7095d5)

## Examples

### Basic query
A query executed within the run scheme with time ID 1.

```
<Query>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <Query><![CDATA[SELECT 1 AS ValueOne]]></Query>
</Query>
```

### Use of parameters

Two queries executed sequentially within the run scheme with time ID 1.

Query 1 stores the results in a resultset.

Query 2 uses the results of action 1 to **execute the query per row** in the resultset.

```
<Query>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <ResultSetName>Products</ResultSetName>
    <Query><![CDATA[SELECT id, price + vat AS priceIncVat FROM shop_table]]></Query>
</Query>

<Query>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <UseResultSet>Products.Results</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT([{id}], ' costs ', [{priceIncVat}])]]></Query>
</Query>
```

### Parameters collection.

Two queries executed sequentially within the run scheme with time ID 1.

Query 1 stores the results in a result set.

Query 2 and 3 use the results of query 1 to execute the query once **with the values of all rows in the result set merged**. Query 2 refers to the results at the parameter, query 3 refers to the results in the use result set property.

```
<Query>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <ResultSetName>Products</ResultSetName>
    <Query><![CDATA[SELECT id FROM products WHERE price = 0]]></Query>
</Query>

<Query>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <UseResultSet>Products</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT('Ids ', [{Results.id[]}], ' have no price.')]]></Query>
</Query>

<Query>
    <TimeId>1</TimeId>
    <Order>3</Order>
    <UseResultSet>Products.Results</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT('Ids ', [{id[]}], ' have no price.')]]></Query>
</Query>
```

### Parameters with a single property

A query that writes the id of a placed order from an API to the database.
```
<Query>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <UseResultSet>MyApiCall</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT('Placed order ', [{Body.Order.Id<>}], '.']]></Query>
</Query>
```

### Parameters mix.
Two queries executed sequentially within the run scheme with time ID 1.

Query 1 stores the results in a result set.

Query 2 uses the results of action 1 to run the query by row in the result set, filling the id parameter with the value of the row and the parameter 'price ' is the values of all rows combined.

```
<Query>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <ResultSetName>Products</ResultSetName>
    <Query><![CDATA[SELECT id, price FROM products]]></Query>
</Query>

<Query>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <UseResultSet>Products.Results</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT([{id}], ' can cost any of these ammounts: ', [{price[]}]))]]></Query>
</Query>
```

### Double iteration.
A query that iterates through an array within an array of result sets and adds each item to the database.

```
<Query>
    <TimeId>1</TimeId>
    <Order>4</Order>
    <UseResultSet>ItemsPerType.Results</UseResultSet>
    <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT('Type: ', [{Body.items[j].type}], ' - ID: ', [{Body.items[j].id}]))]]></Query>
</Query>
```

### Custom character encoding
Two queries that both write a smiley to the database.

The first one does not include character encoding and uses character set "utf8mb4" and collation "utf8mb4_general_ci".

The second one provides character encoding and uses character set "latin1" and collation "latin1_swedish_ci".

```
<Query>
    <TimeId>1</TimeId>
    <Order>35</Order>
    <Query>
        <![CDATA[
        INSERT INTO _wts_tests (information)
        VALUES ('Using the default character set for smiley: 😊')
        ]]>
    </Query>
</Query>

<Query>
    <TimeId>1</TimeId>
    <Order>36</Order>
    <Query>
        <![CDATA[
        INSERT INTO _wts_tests (information)
        VALUES ('Using the latin character set for smiley: 😊')
        ]]>
    </Query>
    <CharacterEncoding>
        <CharacterSet>latin1</CharacterSet>
        <Collation>latin1_swedish_ci</Collation>
    </CharacterEncoding>
</Query>
```

### Custom logging
Here is an example where a query action has its own log settings that are used instead of the log settings of the run scheme with time ID 1.

```
<Query>
    <TimeId>1</TimeId>
    <Order>1</Order>

    <LogSettings>
    </LogSettings>

    <Query><![CDATA[SELECT 1 AS ValueOne]]></Query>
</Query>
```

### Queries in a group
Two queries placed in a group, this allows all queries within the group to be collapsed.
```
<Queries>
    <Query>
        <TimeId>1</TimeId>
        <Order>1</Order>
        <ResultSetName>Products</ResultSetName>
        <Query><![CDATA[SELECT id, price + vat AS priceIncVat FROM shop_table]]></Query>
    </Query>

    <Query>
        <TimeId>1</TimeId>
        <Order>2</Order>
        <UseResultSet>Products.Results</UseResultSet>
        <Query><![CDATA[INSERT INTO _wts_tests (information) VALUES(CONCAT([{id}], ' can costs any of ', [{priceIncVat[]}]))]]></Query>
    </Query>
</Queries>
```

# Generating files
The `GenerateFile` object describes how the files to be generated and stored on the system. For developers: the Generate Files are loaded into the `GenerateFileModel`.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Specific properties of GenerateFile object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| FileLocation | yes | Null | The absolute file location where the file should be stored. A result set can be used for dynamic path building. |
| FileName | yes | Null | The name of the file when it is saved. A result set can be used to dynamically build the name. |
| SingleFile | no | true | If this is set to `true`, 1 file is generated with the desired information.<br><br>If it is not a single file it must refer to an array in the result set, for each item in that list the request is made with the given information.<br><br>If the body per file needs to be different, a body part can use a different index of a result set. See Body (part) for more information. |
| Body | yes | Null | The desired content of the file. See section Body (part) for more information. |

## Explanation of the result set
| Property name | Mandatory |
| ------ | ------ |
| FileName | The name of the file that was saved. |
| FileLocation | The location where the file is stored. |
| Success | Whether or not the file was generated. |

The above fields are readily available (left). If the `SingleFile` value is `false`, the result set for each file is stored in an array with the key "Results" (right).

![visual_resultset_generatefile](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/efe98e08-c2a0-4291-9882-2e7a4c505783)

## Examples
### Base
A GenerateFile executed within the run scheme with time ID 1 to save a text file.

```
<GenerateFile>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>test.txt</FileName>
    <Body>
        <ContentType>text/plain</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>Dit is een test bestand!</Text>
            </BodyPart>
        </BodyParts>
    </Body>
</GenerateFile>
```

### CSV
A GenerateFile executed within the run scheme with time ID 1 to store a CSV file containing information from a result set.
```
<GenerateFile>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>sitemap.csv</FileName>
    <Body>
        <ContentType>text/csv</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>Location,LastModified,ChangeFrequency,Priority</Text>
            </BodyPart>

            <BodyPart>
                <Text>
                    <![CDATA[[{url}],[{lastModified}],[{changeFrequency}],[{priority}]]]>
                </Text>
                <SingleItem>false</SingleItem>
                <UseResultSet>SitemapSimple.Results</UseResultSet>
            </BodyPart>
        </BodyParts>
    </Body>
</GenerateFile>
```

### XML
A GenerateFile executed within the run scheme with time ID 1 to store an XML file containing information from a result set.
```
<GenerateFile>
    <TimeId>1</TimeId>
    <Order>2</Order>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>sitemap.xml</FileName>
    <Body>
        <ContentType>application/xml</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>
                    <![CDATA[<?xml version="1.0" encoding="utf-8" standalone="yes"?>
                    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
                    ]]>
                </Text>
            </BodyPart>

            <BodyPart>
                <Text>
                    <![CDATA[	<url xnkbs="">
                    <loc>[{url}]</loc>
                     <lastmod>[{lastModified}]</lastmod>
                     <changefreq>[{changeFrequency}]</changefreq>
                     <priority>[{priority}]</priority>
                    </url>
                    ]]>
                </Text>
                <SingleItem>false</SingleItem>
                <UseResultSet>Sitemap.Results</UseResultSet>
            </BodyPart>

            <BodyPart>
                <Text><![CDATA[</urlset>]]></Text>
            </BodyPart>
        </BodyParts>
    </Body>
</GenerateFile>
```

### Multiple Files.
A GenerateFile executed within the run scheme with time ID 1 to store a sitemap XML file per language where the name and content is different for each file.

Body part one and three define the XML elements for the start and end. Body part two deals with the different results with the index of the GenerateFile action to add within it all the values from an array.
```
<GenerateFile>
    <TimeId>1</TimeId>
    <Order>3</Order>
    <UseResultSet>Sitemaps.Results</UseResultSet>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>sitemap_[{language}].xml</FileName>
    <SingleFile>false</SingleFile>
    <Body>
        <ContentType>application/xml</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>
                    <![CDATA[<?xml version="1.0" encoding="utf-8" standalone="yes"?>
                    <urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9" xmlns:xhtml="http://www.w3.org/1999/xhtml">
                    ]]>
                </Text>
            </BodyPart>

            <BodyPart>
                <Text>
                    <![CDATA[	<url xnkbs="">
                     <loc>[{Results[j].url}]</loc>
                     <lastmod>[{Results[j].lastModified}]</lastmod>
                     <changefreq>[{Results[j].changeFrequency}]</changefreq>
                     <priority>[{Results[j].priority}]</priority>
                    </url>
                    ]]>
                </Text>
                <SingleItem>false</SingleItem>
                <UseResultSet>SitemapMultipleLanguages.Results</UseResultSet>
                <ForceIndex>true</ForceIndex>
            </BodyPart>

            <BodyPart>
                <Text><![CDATA[</urlset>]]></Text>
            </BodyPart>
         </BodyParts>
    </Body>
</GenerateFile>
```

### Custom logging
The generate file has its own log settings that are used instead of the log settings of the run scheme with time ID 1.
```
<GenerateFile>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>test.txt</FileName>
    <Body>
        <ContentType>text/plain</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>Dit is een test bestand!</Text>
            </BodyPart>
        </BodyParts>
    </Body>

    <LogSettings>
    </LogSettings>
</GenerateFile>
```

### Generate files in a group
Two generate files placed in a group, this allows all generate files within the group to be collapsed.
```
<GenerateFiles>
    <GenerateFile>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <FileLocation>C:/temp/</FileLocation>
    <FileName>test.txt</FileName>
    <Body>
        <ContentType>text/plain</ContentType>
        <BodyParts>
            <BodyPart>
                <Text>Dit is een test bestand!</Text>
            </BodyPart>
        </BodyParts>
    </Body>
  </GenerateFile>

    <GenerateFile>
        ....
    </GenerateFile>
</GenerateFiles>
```

# Importing files
The `ImportFile` actions describe the files to be imported. For developers: the Import Files are loaded into the `ImportFileModel`.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Specific properties of ImportFile object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| FilePath| yes | Null | The absolute location of the file, including name and extension. Can use a result set for dynamic path building. |
| Separator| no| , (comma) | The separator character used for the columns. The value can be a string, \t (as in tab) is supported by the WTS. |
| HasFieldNames | no | true | If the file has field names, they are added to the result set and the file content is read from line 2, the values are then linked to the associated field name.<br><br>When the file has no field names, the file is read in from line 1 and the values linked to the index.<br><br>See section "Result set" for more information. |
| SingleFile | no | true | Imports 1 file into a result set.<br><br>If it is not a single file it must be referenced to an array in the result set, for each item in that list the file is imported. |

## Explanation of the result set
The result set depends on whether the import has field names or not.

**With fieldsnames**
| Property name | Explaination |
| ------ | ------ |
| Succes | Trueor false based on whether the import was successful. When the file does not exist or an exception shows up, false is returned |
| Fields | An array containing the names of the various fields, in order of how they appear in the file. |
| Results | An array containing all the values of the file. Per index of the array, the values can be retrieved with the field name. |

The above fields are readily available (left). If the `SingleFile` value is `false`, for each import the result set is stored in an array with the key "Results" (right).
![fileimport_withfieldnames](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/fc1a0542-1c5a-4a72-a0d6-e93ff8a95dd8)

**Without field names**
| Property name | Explaination |
| ------ | ------ |
| Success | True or false based on whether the import succeeded. If the file does not exist or it shows an exception, false is returned. |
| Results | An array containing all the values of the file. Each index is a collection of columns in which the values can be retrieved with the index. |

De bovenstaande velden zijn direct beschikbaar (links). Als de SingleFile waarde false is wordt voor elke import de result set opgeslagen in een array met de key "Results" (rechts).

![fileimport_without_fieldnames](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/1f8e4e9a-04ba-4f21-95f6-d064c7056479)

## Examples

### Basic
An import file executed within the run scheme with time ID 1 where the file is loaded with column names and split on a comma.
```
<ImportFile>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <ResultSetName>ImportedFiled</ResultSetName>
  <FilePath>C:\Temp\Import\file1.csv</FilePath>
</ImportFile>
```

### Custom separator
An import file executed within the run scheme with time ID 1 where the file is loaded with column names and split on a tab.
```
<ImportFile>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <ResultSetName>ImportedFiled</ResultSetName>
  <FilePath>C:\Temp\Import\file1.csv</FilePath>
  <Separator>\t</Separator>
</ImportFile>
```

### Without field names.
An import file executed within the run scheme with time ID 1 where the file is loaded without column names and is split on a comma.
```
<ImportFile>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <ResultSetName>ImportedFiled</ResultSetName>
  <FilePath>C:\Temp\Import\file1.csv</FilePath>
  <HasFieldNames>false</HasFieldNames>
</ImportFile>
```

### Importing multiple files.
An import file that is run per result in the result set of FileNames where the file path is built dynamically.
```
<ImportFile>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <ResultSetName>ImportedFiled</ResultSetName>
  <UseResultSet>FileNames.Results</UseResultSet>
  <FilePath><![CDATA[C:\Temp\Import\[{fileName}].csv]]></FilePath>
  <SingleFile>false</SingleFile>
</ImportFile>
```

### Custom logging
The import file has its own log settings that are used instead of the log settings of the run scheme with ID 1.
```
<ImportFile>
  <TimeId>1</TimeId>
  <Order>1</Order>

  <LogSettings>
  </LogSettings>

  <ResultSetName>ImportedFiles</ResultSetName>
  <FilePath>C:\Temp\Import\file1.csv</FilePath>
</ImportFile>
```

### Import files in a group
Two import files placed in a group, this allows all import files within the group to be collapsed.
```
<ImportFiles>
  <ImportFile>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <ResultSetName>ImportedFiled</ResultSetName>
    <FilePath>C:\Temp\Import\file1.csv</FilePath>
  </ImportFile>

  <ImportFile>
    ...
  </ImportFile>
</ImportFiles>
```

# HTTP requests / HTTP API's
The `HttpApi` object describes HTTP requests to be made to an API/website. For developers: the HTTP APIs are loaded into the HttpApiModel.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Properties of HttpApi
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Url | yes | Null | The full URL to be used for the request. A result set from a previous action can be used to dynamically build the URL. See the Result sets section for more information. |
| Method | yes | Null | The HTTP method to use for the request (Get/Post). |
| SingleRequest | no | true | Determines whether 1 request is made with the given information.<br><br>If **not** a single request, an array in the result set must be referenced, for each item in that list the request is made with the given information. The value '[i]' is replaced by the index of the array.<br><br>See Result sets for more information. |
| NextUrlProperty | no | Null | The name of the property in the body that specifies the next URL, for example with paging in an API.<br><br>When a property is specified, the next URL is automatically called until `null` or an empty string is returned.<br><br>When a property is specified the result set is always built with the individual results, see section "Result set" further on and then the right diagram.<br><br>Works in combination with "SingleRequest", this process will be executed for each URL. |
| Headers | no | empty arrray | Headers to add to the request. See the section Headers further down for more information. |
| Body | no | Null | The body to add to the request. See the Body (part) page for more information. |
| ResultContentType | no | Null | Forces the content type to the entered value. This can be used if the result is returned as plain text when it should be converted to a particular type. |
| IgnoreSSLValidationErrors | no | false | Allow the connection to continue if there is an ssl-certifcation error (e.g. due to an invalid certificate). this option would only be used for test environments and never for production |

Header fields
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Name | yes | Null | The name of the header to be added to the request. |
| Value | yes | Null | The value of the header to be added to the request. |
| UseResultSet | no | Null | The name of the results of another action to use for the value of the header. See the Result sets section for more information. |

The result set
| Property name | Explaination |
| ------ | ------ |
| Url | The URL used while executing the request. |
| StatusCode | Integer value of the response's status code. |
| {Response header name} | Each header returned with the response is stored in the result set with the name of the header. |
| {Response content header name} | The content of each header returned with the response is stored in the result set with the name of the header. |
| Body | The body of the response. Json and XML are converted to objects that can be stepped into, if not this contains pure text. |
| BodyPlainText | The body of the response in text form, regardless of content type. |

The above fields are readily available (left). If the SingleRequest value is false, for each request the result set is stored in an array with the key "Results" (right).

![HTTPapi](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/73421840-e0a4-4101-83ae-80f1c0845e50)

## Examples
### Basic URL call
An HTTP API Get request that is executed within the run scheme with time ID 1.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Url>https://test.test/api/number</Url>
  <Method>Get</Method>
</HttpApi>
```

### URL with parameters.
An HTTP API Get request executed within the run scheme with time ID 1. The URL is dynamically determined based on the value contained in the result set "MyResult".
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <UseResultSet>MyResult</UseResultSet>
  <Url>https://test.test/api/number/[{Results[i].ValueOne}]</Url>
  <Method>Get</Method>
</HttpApi>
```

### Multiple requests
An HTTP API Get request that is executed within the run scheme with time ID 1. The request is executed per row of the result set "NewProducts" where the URL is populated with the information of that row.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <ResultSetName>ProductInformation</ResultSetName>
  <UseResultSet>NewProducts.Results</UseResultSet>

  <Url>https://test.test/api/product/[{id}]</Url>
  <Method>Get</Method>
  <SingleRequest>false</SingleRequest>
</HttpApi>
```

### Custom headers.
Two HTTP API Get requests executed sequentially within the run scheme with time ID 1. HTTP API 1 adds a header that JSON is expected. HTTP API 2 adds a header that XML is expected.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Url>https://test.test/api/number</Url>
  <Method>Get</Method>

  <Headers>
    <Header>
      <Name>Accept</Name>
      <Value>application/json</Value>
    </Header>
  </Headers>
</HttpApi>

<HttpApi>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <Url>https://test.test/api/number</Url>
  <Method>Get</Method>

  <Headers>
    <Header>
      <Name>Accept</Name>
      <Value>application/xml</Value>
    </Header>
  </Headers>
</HttpApi>
```

### Custom header parameters.
An HTTP API Get request that is executed within the run scheme with time ID 1. The header includes a bearer token that comes from a query.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <Url>https://test.test/api/authorized-page</Url>
  <Method>Get</Method>

  <Headers>
    <Header>
      <Name>Authorization</Name>
      <Value>Bearer [{Results[i].token}]</Value>
      <UseResultSet>AuthInformation</UseResultSet>
    </Header>
  </Headers>
</HttpApi>
```

### Custom Body.
An HTTP API Post request that is executed within the run scheme with time ID 1. In the body, a JSON object is passed along with properties for a title and id.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Url>https://test.test/api/number</Url>
  <Method>Get</Method>

  <Body>
    <ContentType>application/json</ContentType>
    <BodyParts>
      <BodyPart>
        <Text>{"Title": "Bestelling", "Id": 12345}</Text>
      </BodyPart>
    </BodyParts>
  </Body>
</HttpApi>
```

### Body parameters.

An HTTP API Post request that is executed within the run scheme with time ID 1. In the body, a JSON object is passed along with properies for a title, id and orderlines.

The first body part starts the JSON object and sets the values at head level.

The second body part is placed as an array after the first body part by row in the result set.

The third body part is placed at the end and closes the JSON object again. This ensures that the final result is a valid JSON object string.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>3</Order>
  <Url>https://test.test/api/add</Url>
  <Method>Post</Method>

  <Body>
    <ContentType>application/json</ContentType>
    <BodyParts>
      <BodyPart>
        <Text>{"Title": "Order", "Id": [{Results[i].Id}], "OrderLines":</Text>
        <UseResultSet>CreatedOrder</UseResultSet>
      </BodyPart>

      <BodyPart>
        <Text>{"Id": [{Results[i].Id}], "ProductId": [{Results[i].ProductId}], "ProductName": "[{Results[i].Name}]"}</Text>
        <SingleItem>false</SingleItem>
        <UseResultSet>CreatedOrderLines</UseResultSet>
      </BodyPart>

      <BodyPart>
        <Text>}</Text>
      </BodyPart>
    </BodyParts>
  </Body>
</HttpApi>
```

### Iterative next page
Two HTTP API Get requests executed within the run scheme with time ID 1.

HTTP API 1 starts a request on page 1 to retrieve 100 items and continues until `nextUrl` is `null` or empty text.

HTTP API 2 starts a request by type on page 1 to retrieve 100 items of that type and continues until `nextUrl` is `null` or empty text.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Url><![CDATA[https://test.test/api/items?page=1&pageSize=100]]></Url>
  <Method>Get</Method>
  <ne>nextUrl</NextUrlProperty>
</HttpApi>

<HttpApi>
  <TimeId>1</TimeId>
  <Order>3</Order>
  <ResultSetName>ItemsPerType</ResultSetName>
  <UseResultSet>ItemTypes.Results</UseResultSet>
  <Url><![CDATA[https://test.test/api/type-items?type=[{itemType}]&page=1&pageSize=100]]></Url>
  <Method>Get</Method>
  <SingleRequest>false</SingleRequest>
  <NextUrlProperty>nextUrl</NextUrlProperty>
</HttpApi>
```

### Request per result with result set per result.
An HTTP API request that is executed per order where the body is constructed with the contents of the order and of the corresponding order uses the corresponding order lines.

The first body part can use the information in the result set Orders for the index of the iteration of the HTTP API.

The second body part is added per result set in `OrderLines`. Because `ForceIndex` is set to `true`, from `OrderLines.Results` the results are used from the index of the iteration of the HTTP API. Then index `j` allows the results to be used from the appropriate row.

```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>3</Order>
  <Url>https://localhost:44306/api/Test/orders</Url>
  <Method>Post</Method>
  <SingleRequest>false</SingleRequest>
  <UseResultSet>Orders.Results</UseResultSet>

  <Body>
    <ContentType>application/json</ContentType>
    <BodyParts>
      <BodyPart>
        <Text>{"OrderId": "[{orderId}]", "Customer": "[{customer}]", "OrderLines":</Text>
        <UseResultSet>Orders.Results[i]</UseResultSet>
      </BodyPart>

      <BodyPart>
        <Text>{"OrderLineId": "[{Results[j].orderLine}]", "Product": "[{Results[j].product}]"}</Text>
        <SingleItem>false</SingleItem>
        <UseResultSet>OrderLines.Results</UseResultSet>
        <ForceIndex>true</ForceIndex>
        <SingleItem>false</SingleItem>
      </BodyPart>

      <BodyPart>
        <Text>}</Text>
      </BodyPart>
    </BodyParts>
  </Body>
</HttpApi>
```

### Custom logging.
The HTTP API Get request has its own log settings that are used instead of the log settings of the run scheme with time ID 1.
```
<HttpApi>
  <TimeId>1</TimeId>
  <Order>1</Order>

  <LogSettings>
  </LogSettings>

  <Url>https://test.test/api/number</Url>
  <Method>Get</Method>
</HttpApi>
```

### HTTP APIs in a group
Two HTTP APIs placed in a group, this allows all HTTP APIs within the group to be collapsed.
```
<HttpApis>
  <HttpApi>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <Url>https://test.test/api/number</Url>
    <Method>Get</Method>

    <Headers>
      <Header>
        <Name>Accept</Name>
        <Value>application/json</Value>
      </Header>
    </Headers>
  </HttpApi>

  <HttpApi>
    ...
  </HttpApi>
</HttpApis>
```

# GenerateCommunication
The `GenerateCommunication` object describes how communications should be generated and possibly sent directly to recipients (the alternative to sending directly is to use a queue in combination with the `Communication` action, in Wiser the queue is used by the communication module, among others). For developers: the Generate communications are loaded into the `GenerateCommunicationModel`.

This chapter describes only the specific properties. See the Actions chapter for information about the default fields.

## Properties of GenerateCommunication
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| CommunicationType | No | Email | The type of communication to be generated. See the 'Communication' section for the types supported. |
| Identifier | No | empty string | An identifier that is returned with the result. This can be set dynamically when multiple communications need to be generated. See the 'Result sets' section for more information. |
| ReceiverName | No | Null | The name of the receiver. When filled and the number of values is equal to the number of values at Receiver, the name is added. This can be set dynamically. Multiple names can be specified with semicolon ( ; ). See the Result sets section for more information. |
| Receiver | yes | Null | The recipient of the communication, this can be an email address for mail or a phone number for SMS/WhatsApp. This can be set dynamically. Multiple names can be specified with semicolon ( ; ). See the 'Result sets' section for more information. |
| AdditionalReceiver | No | Null | Optional recipients of the message. Currently only supported for emails in the BCC. This can be set dynamically. Multiple names can be specified with semicolon ( ; ). See the 'Result sets' section for more information. |
| SenderName | No | Null | The name of the sender. If this is empty, the default set in the `Communication` action type is used. This can be set dynamically. See the 'Result sets' section for more information. |
| Sender | no | Null | Email/phone number/identifier of the sender. If this is empty, the default set in the `Communication` action type is used. This can be set dynamically. See the 'Result sets' section for more information. |
| ReplyTo |no  | Null | Where people can send a reply to. Depending on the type, this value is set or not set, like Email, this fills the "Reply to". This can be set dynamically. See the 'Result sets' section for more information. |
| Subject | yes | Null | The subject of the message. This can be set dynamically. See the 'Result sets' section for more information. |
| Body | no | Null | The content of the message and is constructed through Body parts. See the 'Body (part)' page for more information. |
| SingleCommunication | no | true | Whether to generate a single communication or to generate a collection. When `true`, it should refer to a single object/rule. When `false`, it should refer to an array. |
| SkipQueue | no | Null | Whether the message should be queued or sent directly. **Note**: If the message is queued the WTS will process it as set in the `communication` action and also make multiple attempts if something goes wrong. If no queue is used and sending goes wrong it will **not** automatically retry. |
| SmtpSettings | depends on `CommunicationType` | Null | The SMTP settings to be used when the queue is skipped when generating emails. See the `Communication` action for more information. |
| SmsSettings | depends on `CommunicationType` | Null | The SMS settings to be used when the queue is skipped when generating SMS/WhatsApp messages. See the `Communication` action for more information. |

The result set
The above fields are readily available (left). If `SingleCommunication` value is `false`, a result set for each communication message generated is stored in an array with the ket "Results" (right).

![GenerateCommunication](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/17c2af82-f97a-4d99-bfd3-75b4ca0c2189)

## Examples
### Basic
A GenerateCommunication executed within the run scheme with time ID 1 to generate and queue an email message with a fixed recipient and content.

```
<GenerateCommunication>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<CommunicationType>Email</CommunicationType>
	<ReceiverName>WTS</ReceiverName>
	<Receiver>wts@domain.com</Receiver>
	
	<Subject>WTS communication generation</Subject>
	<Body>
	<ContentType>text/plain</ContentType>
		<BodyParts>
			<BodyPart>
				<Text>
					<![CDATA[
						<h1>Test</h1>
						<p>This is a test message!</p>
					]]>
				</Text>
			</BodyPart>
		</BodyParts>
	</Body>
</GenerateCommunication>
```

### Using result set.
A GenerateCommunication executed within the run scheme with time ID 1 to generate and queue an email message per result from a query. All information is set dynamically. For a dynamic body, see Body (part) for more information.
```
<GenerateCommunication>
	<TimeId>1</TimeId>
	<Order>2</Order>
	<CommunicationType>Email</CommunicationType>
	<ReceiverName>[{name}]</ReceiverName>
	<Receiver>[{email}]</Receiver>
	<Sender>[{senderEmail}]</Sender>
	<SenderName>[{senderName}]</SenderName>
	<ReplyTo>[{replyTo}]</ReplyTo>
	<UseResultSet>MailInfo.Results[0]</UseResultSet>
	
	<Subject>[{subject}]</Subject>
	<Body>
	<ContentType>text/plain</ContentType>
		<BodyParts>
			<BodyPart>
				<Text>
					<![CDATA[
						<h1>Test</h1>
						<p>This is a test message!</p>
					]]>
				</Text>
			</BodyPart>
		</BodyParts>
	</Body>
</GenerateCommunication>
```

### Send directly
A GenerateCommunication executed within the run scheme with time ID 1 to generate an email and send it immediately.

```
<GenerateCommunication>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<CommunicationType>Email</CommunicationType>
	<ReceiverName>WTS</ReceiverName>
	<Receiver>wts@happyhorizon.dev</Receiver>
	<Sender>wts@happyhorizon.dev</Sender>
	<SenderName>WTS</SenderName>
	<SkipQueue>true</SkipQueue>
	
	<Subject>BCC en directe mail test</Subject>
	<Body>
		<ContentType>text/plain</ContentType>
		<BodyParts>
			<BodyPart>
				<Text>
					<![CDATA[
						<h1>Test</h1>
						<p>This is a test message sent directly via SMTP!</p>
					]]>
				</Text>
			</BodyPart>
		</BodyParts>
	</Body>
	
	<SmtpSettings>
		<Host></Host>
		<Username></Username>
		<Password></Password>
		<UseSsl>true</UseSsl>
		<Port>25</Port>
	</SmtpSettings>
</GenerateCommunication>
```

# Communication (sent out e-mails and SMS messages)
The `Communication` object describes how to handle the communication placed in the queue (table wiser_communication_generated). Also, this action type also handles the created communications in the communication module from Wiser. For developers: communications are loaded into the `CommunicationModel`. Several of the classes and enums used are in the GCL.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Types of communication
| Name | Explaination |
| ------ | ------ |
| Email | Handles all email communication. |
| Sms | Handles all SMScommunication. |
| WhatsApp | Handles all WhatsApp communication. |

Email service provider types
| Name | Explaination |
| ------ | ------ |
| Smtp | Default SMTP server. |
| SmtPeterRestApi | Use the Rest API of provider '[SmtPeter](https://www.smtpeter.com/)'  |

SMS service provider types
| Name | Explaination |
| ------ | ------ |
| Twilio | SMS is sent through provider [Twilio](https://www.twilio.com/). |
| Cm | SMS is sent through provider [CM.COM](https://www.cm.com). |

## Properties of the Communication object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Type | no | Email | The type of communication to handle this action. See subsection "Communication Types" for more information. |
| EmailAddressForErrorNotifications | no | Null | An email address to which the error mail will be sent when messages cannot be delivered. |
| MaxNumberOfCommunicationAttempts | no | 5 | The maximum number of attempts when sending the message. |
| MaxDelayInHours | no | 0 | The maximum number of hours that the message will still be attempted to be sent. At 0, there is no limit. |
| ConnectionString |no  | Null | A connection string for the connection to the database. If left blank, the connection string from the `configuration` is used. |
| SmtpSettings | depends on `Type ` | Null | The settings for the SMTP by email type. |
| SmsSettings | depends on `Type ` | Null | The settings for the SMS provider by SMS type. |

## Properties of the SmtpSettings object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Provider | Nee | Smtp | The email service provider to be used for sending emails. See subsection "Email service provider types" for more information. |
| Host | Depends on `Provider` | Null | Host url. |
| Username | Depends on `Provider` | Null | The username to log in with. |
| Password | Depends on `Provider` | Null | The password to log in with. |
| UseSsl | Depends on `Provider` | Null | Whether to use SSL. |
| Port | Depends on `Provider` | Null | The port to connect to. |
| SenderEmailAddress | no | Null | The email address to use as the sender if no sender email address is specified in the `wiser_communication_generated` table in the database. |
| SenderName | no | Null | The name to use as the sender if no sender name is specified when communicating in the `wiser_communication_generated` table in the database. |
| SmtPeterSettings.ApiAccessToken | Depends on `Provider` | Null | If the provider is `SmtPeterRestApi` then the access token for the API used in the request for authentication can be entered here. |

## Properties of the SmsSettings object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Provider | yes | Null | The SMS service provider to be used for sending the SMS. See subsection "SMS service provider types" for more information. |
| ProviderId | yes | Null | The ID for the provider to authenticate. |
| AuthenticationToken | no | Null | An authentication token as additional authentication with the provider if needed. Currently, this is only required for `Twilio`. |
| SenderPhoneNumber | no | Null | The phone number to use as the sender if no sender phone number is specified when communicating in the database. |
| SenderName | no | Null | The name to use as the sender if no sender name is specified when communicating in the database. |

| Property name | Explaination |
| ------ | ------ |
| Type | The type of communication that was performed. |
| Processed | How many were handled successfully. |
| Failed | How many failed. |
| Total | How many total were handled. |

The fields above are direct available in the resultset:
![CommunicationResultSet](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/9db68569-f1e0-438d-a361-5a7ab0600f6e)

## Examples
### Email
**SMTP**
A communication that sends emails within the run scheme with time ID 1 through a normal SMTP server. In case of errors, a mail is sent to the email address specified in EmailAddressForErrorNotifications.
```
<Communication>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Type>Email</Type>
  <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

  <SmtpSettings>
    <Host>host</Host>
    <Username>username</Username>
    <Password>password</Password>
    <UseSsl>true</UseSsl>
    <Port>25</Port>
  </SmtpSettings>
</Communication>
```

**SmtPeter Rest API**
A communication that sends emails within the run scheme with time ID 1 via SmtPeter's Rest API.

If no sender and sender_name are set in the communication in the database then the default values set in the SmtpSettings are used.
```
<Communication>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Type>Email</Type>
  <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

  <SmtpSettings>
    <Provider>SmtPeterRestApi</Provider>
    <SenderEmailAddress>defaultSenderEmailAddress</SenderEmailAddress>
    <SenderName>defaultSenderName</SenderName>

    <SmtPeterSettings>
      <ApiAccessToken>accessToken</ApiAccessToken>
    </SmtPeterSettings>
  </SmtpSettings>
</Communication>
```

### SMS
**Via vendor 'Twilio' (twilio.com).**
A communication that sends SMS messages within the run scheme with time ID 1 via Twilio.

If no sender is set in the communication in the database then the default value set in the SmsSettings is used.

```
<Communication>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Type>Sms</Type>
  <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

  <SmsSettings>
    <Provider>Twilio</Provider>
    <ProviderId>accountId</ProviderId>
    <AuthenticationToken>authenticationCode</AuthenticationToken>
    <SenderPhoneNumber>phoneNumber</SenderPhoneNumber>
  </SmsSettings>
</Communication>
```

**Via supplier 'CM' (cm.com).**
A communication that sends SMS messages within the run scheme with time ID 1 through CM.

If no sender_name is set in the communication in the database then the default value set in the SmsSettings is used.
```
<Communication>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Type>Sms</Type>
  <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

  <SmsSettings>
    <Provider>Cm</Provider>
    <ProviderId>apiKey</ProviderId>
    <SenderName>senderName</SenderName>
  </SmsSettings>
</Communication>
```

To use CM's SMS functionality you need to have an account with the `Messaging Gateway API` added. When this is added to the account you will need to enter the `Product token` at `ProviderId`.

### Custom logging
The communication has its own log settings that are used instead of the log settings of the run scheme with time ID 1.
```
<Communication>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <Type>Email</Type>
  <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

  <SmtpSettings>
    <Host>host</Host>
    <Username>username</Username>
    <Password>password</Password>
    <UseSsl>true</UseSsl>
    <Port>25</Port>
  </SmtpSettings>

  <LogSettings>
  </LogSettings>
</Communication>
```

### Communications in a group
Two communications placed in a group, allowing all communications within the group to be collapsed.
```
<Communications>
  <Communication>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <Type>Email</Type>
    <EmailAddressForErrorNotifications>errorEmail</EmailAddressForErrorNotifications>

    <SmtpSettings>
      <Host>host</Host>
      <Username>username</Username>
      <Password>password</Password>
      <UseSsl>true</UseSsl>
      <Port>25</Port>
    </SmtpSettings>
  </Communication>

  <Communication>
   ...
  </Communication>
</Communications>
```

#Handle Wiser imports
The `WiserImport` object describes how to process the imports placed through the Wiser Import Module. For developers: the Wiser imports are loaded into the `WiserImportModel`.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Properties of the WiserImport object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| TemplateId | no | 0 | An ID of a `mailtemplate` entity within Wiser to manage the subject and content of mail/task alerts. If no ID is entered, the default texts are used. See section "Template" for more information. |
| ConnectionString | no | Null | A connection string for the connection to the database. If left blank, the connection string from the configuration is used. |

**Mail template settings**
When an import is ready, the user can be notified via an email and a task alert within Wiser. English texts are used for this by default:
| Content | Used in| Default text |
| ------ | ------ | ------ |
| Subject | Email and task alert | `Import[if({name}!)] with the name '{name}'[endif] from {date:DateTime(dddd\\, dd MMMM yyyy,en-US)} did [if({errorCount}=0)]finish successfully[else](partially) go wrong[endif]` |
| Template | Email | `<p>The import started on {startDate:DateTime(HH\\:mm\\:ss)} and finished on {endDate:DateTime(HH\\:mm\\:ss)}. The import took a total of {hours} hour(s), {minutes} minute(s) and {seconds} second(s).</p>[if({errorCount}!0)] <br /><br />The following errors occurred during the import: {errors}[endif]` |

To use your own texts, for example to notify customers in another language, a "mailtemplate" within Wiser can be used, by default these are created within the "Master data module".

Within the "mailtemplate" a number of fields can be used, this is language code dependent.

| Field | Explaination |
| ------ | ------ |
| Sender email | The email address displayed as the sender. If left blank, the "SenderEmailAddress" must be entered for communication in the WTS configuration. |
| Sender name | The name displayed as the sender. If left blank, the "SenderName" may optionally be entered for communication in the WTS configuration. |
| Subject | The subject of the mail and the content of the task alert, possible to use replacements. If left blank, the default "Subject" is used. |
| Template | The content of the mail, possible to use replacements. If left blank, the default "Template" is used. |

### Replacements
The following replacements are available.
| Replacement| Explaination |
| ------ | ------ |
| name | Import name. |
| date | The current date and time. |
| errorCount | The number of errors that occurred during the import. |
| startDate | The date and time when the import had started. |
| endDate | The date and time when the import was completed. |
| hours | The hours of elapsed time (to be used in conjunction with "minutes" and "seconds"). |
| minutes | The minutes of elapsed time (to be used in conjunction with "hours" and "seconds"). |
| seconds | The seconds of elapsed time (to be used in conjunction with "hours" and "minutes"). |
| errors | Alle foutmeldingen die zijn gegeven. Wordt automatisch omringt door `<ul><li><pre> </pre></li></ul>`. |

The result set
| Property name | Explaination |
| ------ | ------ |
| Database | The name of the database where the import took place. |
| Success | The number of imports successfully completed during the run. |
| WithWarnings | The number of imports completed with errors during the run. |
| Total | The total number of imports completed during the run. |

The above fields are immediately available.
![ImportResultSet](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/5f421b3e-310e-4c21-b6d4-258080770578)

## Examples
### Basic
A Wiser import executed within the run scheme with time ID 1 on the database as specified in the configuration connection string.
```
<WiserImport>
  <TimeId>1</TimeId>
  <Order>1</Order>
</WiserImport>
```

### Custom connection string.

Two Wiser imports performed within the run scheme with time ID 1, each on a different database.

```
<WiserImport>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <ConnectionString>server=db1.domain.com;port=3306;uid=demowiser2;pwd=demowiser2;database=demo_wiser2;pooling=true;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
</WiserImport>

<WiserImport>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <ConnectionString>server=db2.domain.com;port=3306;uid=demowiser2;pwd=demowiser2;database=demo_wiser2;pooling=true;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
</WiserImport>
```

### Template

A Wiser Import that is executed within the run scheme with time ID 1 where the mail and task alert information is extracted from the template of the specified ID.

```
<WiserImport>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <TemplateId>template ID</TemplateId>
</WiserImport>
```

### Custom logging

The Wiser import has custom log settings that are used instead of the log settings of the run scheme with time ID 1.

```
<WiserImport>
  <TimeId>1</TimeId>
  <Order>1</Order>
  
  <LogSettings>
  </LogSettings>
</WiserImport>
```

### Wiser Imports in a group

Two Wiser imports placed in group, this allows all Wiser imports within the group to be collapsed.

```
<WiserImports>
  <WiserImport>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <ConnectionString>server=db2.happygeeks.dev;port=25060;uid=demowiser2;pwd=demowiser2;database=demo_wiser2;pooling=true;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
  </WiserImport>

  <WiserImport>
    ...
</WiserImports>
```

# Handle generation of Branches created in Wiser (BrancheQueue)
Allows the queue of branches created in Wiser to be processed. This involves creating new branches and merging/synchronizing existing branches to the main branch.

In Wiser, a user can indicate that they want to create a new branch, or merge an existing branch. At that point, some things can be set up, such as which entities should be copied to the new branch and which changes should be copied when merging a branch.

Next, a line is added to the `wiser_branches_queue` table in the original branch's database. This contains what time to start the corresponding action and a JSON object with all the settings chosen in Wiser.

Using the `BranchQueue` function in the WTS, the WTS looks to see if there are any lines in that table where `started_on` is empty and `start_on` is less than or equal to the current date and time. The WTS then handles those lines. After the WTS finishes, a message is sent via Wiser's calendar to the user who requested the action.

## Properties of the BranchQueue object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| UsernameForManagingBranches | no |  | Creating and deleting databases for the branch requires certain permissions (see section "Database permissions" for more information).<br><br>This is created because with normal database users we usually do not want the rights for creating and deleting a database. In this way, a user can be created that is only used for this specific action in the WTS. |
| PasswordForManagingBranches | no |  | See explanation above, only this is then the password of that user.<br><br>Note: preferably use variables from the secret file in this so you don't have passwords directly in the XML content of the action! |

## Database permissions
Using the branch functionality requires a user in the database who has the following permissions at the server level:

* Alter
* Alter routine
* Create
* Create routine
* Create temporary tables
* Create view
* Delete
* Drop
* Event
* Index
* Insert
* Lock tables
* Select
* Show databases
* Show view
* Trigger
* Update

## Example
Complete configuration where this functionality runs once per minute:
```
<Configuration>
	<ServiceName>Process branch queue</ServiceName>
    <ConnectionString>abc</ConnectionString>
    
    <LogSettings>
    	<LogRunBody>false</LogRunBody>
    </LogSettings>
    
    <RunSchemes>
    	<RunScheme>
        	<Type>Continuous</Type>
            <TimeId>1</TimeId>
            <Delay>00:01:00</Delay>
         </RunScheme>
    </RunSchemes>
    
    <BranchQueue>
		<TimeId>1</TimeId>
		<Order>1</Order>
		<UsernameForDeletingBranches>user</UsernameForDeletingBranches>
		<PasswordForDeletingBranches>password</PasswordForDeletingBranches>
	</BranchQueue>
</Configuration>
```

#Clean up the Wiser History table (CleanupWiserHistory)
The `CleanupWiserHistory` object describes how long an entity's edit history should be preserved in the `WiserHistory` table.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

The cleanup Wiser histories are loaded into the `CleanupWiserHistoryModel`.

## Properties of the CleanupWiserHistory object.
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| EntityName | yes | Null | The name of the entity whose history is to be deleted. |
| TimeToStore | yes | Null | How long to keep the history. Value is specified as a TimeSpan and is subtracted from the DatTime.Now at run time. |
| OptimizeTablesAfterCleanup | no | true | When history is deleted, the table is kept in a list. After performing all actions, the tables in that list are optimized.<br><br>**Note** that when this is set to `false` the tables can still be optimized by other actions where this is set to `true`. |


## The result set
| Property name | Explaination |
| ------ | ------ |
| Success | Whether the item cleanup was successful or not. |
| EntityName | The name of the entity whose history has been cleansed. |
| CleanupDate | The date and time from when the history was to be cleaned up. (Note that this is not the time when the action itself was performed). |
| HistoryRowsDeleted | The number of lines deleted from the database. |

![CleanupWiserHistoryResultSet](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/fbb241f7-f684-4c61-bfe6-d9ab5df64475)

## Examples
### Basic

A CleanupWiserHistory executed within the run scheme with time ID 1 deleting the history of entities of type Basketof more than 30 days ago.

```
<CleanupWiserHistory>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<EntityName>Basket</EntityName>
	<TimeToStore>7.00:00:00</TimeToStore>
</CleanupWiserHistory>
```

### CleanupWiserHistories in and group.

Two cleanup Wiser history actions placed in a group, this allows all cleanup Wiser histories within the group to be collapsed.

```
<CleanupWiserHistories>
    <CleanupWiserHistory>
        <TimeId>1</TimeId>
        <Order>1</Order>
        <EntityName>Basket</EntityName>
        <TimeToStore>7.00:00:00</TimeToStore>
    </CleanupWiserHistory>
    
    <CleanupWiserHistory>
        ...
    </CleanupWiserHistory>
</CleanupWiserHistories>
```

# Remove obsolete items from the databse (CleanupItem)
The Cleanup Items describe the Wiser items to be cleaned up in the database. For developers, the Cleanup Items are loaded into the `CleanupItemModel`.

This chapter describes only the specific properties. See the Actions section for information about the default fields.

## Properties of the CleanupItem object
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| EntityName | yes| Null | The name of the entity whose items are to be cleaned up. |
| TimeToStore | yes | Null | How long the item should be kept. Value is specified as a `TimeSpan` and is subtracted from the `DateTime.Now` at run time. |
| SinceLastChange | no || false | Or the TimeToStore is based on last change. By default, it looks at the created date. |
| ConnectionString | no | Null | A connection string can be specified to indicate which database to clean up. When left blank, the connection string from the configuration is used. |
| SaveHistory | no | true | Whether the history should be kept of cleaning in `wiser_history`. |
| OnlyWhenNotConnectedItem | no | false | The item is cleaned up only when the item has no `parent_id` and does not appear in `wiser_itemlink` as `item_id`. Can be combined with `OnlyWhenNotDestinationItem`. Works with dedicated item as well as the itemlink tables. |
| OnlyWhenNotDestinationItem | no | false | Item is cleaned up only if the item is not set to other items as `parent_id` and does not appear in `wiser_itemlink` as `destination_id`. Can be combined with `OnlyWhenNotConnectedItem`. Works with dedicated item and itemlink tables. |
| OptimizeTablesAfterCleanup | no | true | When items are deleted, all affected tables (including prefix tables) are kept in a list. After performing all actions, the tables in that list are optimized.<br><br>**Note** that when this is set to false the tables can still be tracked by other actions where this is set to true. |

## The result set
| Property name | Explaination |
| ------ | ------ |
| Success | Whether the item cleanup was successful or not. |
| EntityName | The name/title of the entity that has been cleaned up. |
| CleanupDate | The date and time from when the items were to be cleaned up. (Note that this is not the time when the action itself was performed). |
| ItemsToCleanup | The amount of items found to clean up, this does not include any links and sub-items that have been cleaned up. |
| DeleteAction | The method of cleanup that was set at the time of execution. |

The above fields are immediately available.
![CleanupItemResultSet](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/f56ddd4b-639f-4ec5-9b86-142fabba9d21)

## Examples
### Basic

A CleanupItem that is executed within the run scheme with time ID 1 cleaning up all shopping baskets created more than 7 days ago.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
</CleanupItem>
```

### Cleanup as of last modified time.

A CleanupItem executed within the run scheme with time ID 1 involving all shopping baskets that have not been edited in the past 7 days.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
  <SinceLastChange>true</SinceLastChange>
</CleanupItem>
```

### Cleanup when no parent and not listed as item_id in item link

A CleanupItem executed within the run scheme with time ID 1 where all baskets created more than 7 days ago are cleaned up when the basket has no parent and is not listed as item_id in wiser_itemlink.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
  <OnlyWhenNotConnectedItem>true</OnlyWhenNotConnectedItem>
</CleanupItem>
```

### Cleanup when not parent and not as destination_id in item link

A CleanupItem executed within the run scheme with time ID 1 that cleans up all baskets created more than 7 days ago when no items refer to the basket as parent and the basket is not listed as destination_id in wiser_itemlink.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
  <OnlyWhenNotDestinationItem>true</OnlyWhenNotDestinationItem>
</CleanupItem>
```

### Cleanup when no relationships

A CleanupItem executed within the run scheme with time ID 1 that cleans up all baskets created more than 7 days ago when they have no parent, no other items refer to the basket as parent and the basket is not listed as item_id or destination_id in wiser_itemlink.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
  <OnlyWhenNotConnectedItem>true</OnlyWhenNotConnectedItem>
  <OnlyWhenNotDestinationItem>true</OnlyWhenNotDestinationItem>
</CleanupItem>
```

### Custom connection string.

Two CleanupItems executed within the run scheme with time ID 1 where all shopping baskets created more than 7 days ago are cleaned up. Where the action at order 1 uses the configuration's connection string and the action at order 2 uses a custom connection string.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
</CleanupItem>

<CleanupItem>
  <TimeId>1</TimeId>
  <Order>2</Order>
  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
  <ConnectionString>server=host;port=port;uid=username;pwd=password;database=db;pooling=false;Allow User Variables=True;CharSet=utf8mb4</ConnectionString>
</CleanupItem>
```

### Custom logging

The cleanup item has its own log settings that are used instead of the log settings of the run scheme with time ID 1.

```
<CleanupItem>
  <TimeId>1</TimeId>
  <Order>1</Order>

  <LogSettings>
  </LogSettings>

  <EntityName>Basket</EntityName>
  <TimeToStore>7:00:00:00</TimeToStore>
</CleanupItem>
```

### Cleanup items within a group

Two cleanup items placed in a group, this allows all cleanup items within the group to be collapsed.

```
<CleanupItems>
  <CleanupItem>
    <TimeId>1</TimeId>
    <Order>1</Order>
    <EntityName>Basket</EntityName>
    <TimeToStore>7:00:00:00</TimeToStore>
  </CleanupItem>

  <CleanupItem>
    ...
  </CleanupItem>
</CleanupItems>
```

# Downloading or uploading files via FTPs or sFTP
The Ftp action type describe the FTP actions to be performed and which protocol to use. See Actions for more information about the default fields. For developers: the FTPs are loaded into the  `FtpModel`.

## The properties of an FTP action
| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
| Type | no | Ftps | The protocol/types of FTP connection to use. Use `Ftps` for an FTPS connection and use `Sftp` for an SFTP connection. |
| Action | no | Download | The action to be performed, the options are;<br>**Upload**: upload files.<br>**Download**: download files<br>**FilesInDirectory**: retrieve all the names of files in a directory.<br>**Delete**: performs a delete action |
| EncryptionMode | no | Auto | The encryption mode to be used with an FTPS connection. The options are;<br>**Auto**: Automatic encryption.<br>**None**: No encryption.<br>**Implicit**: Implicit encryption.<br>**Explicit**: Explicit encrypt. |
| Host | yes | Null | The URL or IP address of the server to connect to. |
| Port | yes | Null | The server port number to connect to. |
| User | yes | Null | The username with which to log in. |
| Password | yes | Null | The password with which to log in. |
| From | no | Null | The location of the file or folder* to which the action applies. When left empty in an upload, the body will be used. Can use a result set for dynamic path building.<br><br>* Folders are handled correctly only if `AllFilesInFolder` is set to `true`. |
| Body | no | Null | A body element used to upload a file to the server. |
| To | no | Null | The location of the file or folder* being written to. Can be a result set used for dynamic path building.<br><br>For "FilesInDirectory" and "Delete" actions, this value is not used and does not need to be provided.<br><br>* Folders are handled correctly only if "AllFilesInFolder" is set to true. |
| AllFilesInFolder | no | false | When `true`, the action is performed on all files in the folder. |
| DeleteFileAfterAction | no | false | Deletes the file from the server or local system after the action is complete. Runs only if all files within the action were successful. |
| UsePassive | no | true | For FTPS whether the connection should be passive. |
| SshPrivateKeyPath | no | Null | Bij SFTP het pad naar het bestand met de private key. |
| SshPrivateKeyPassphrase | no | Null | With SFTP, the passphrase for the private key. |
| SingleAction | no | true | Performs the action 1 time on a file or folder. If it is not a single action it must reference an array in the result set, for each item in that list before the action is executed. |

## The result set
| Property name | Explaination |
| ------ | ------ |
| FromPath |The path from where the action takes place.  |
| ToPath | The path to where the action takes place. |
| Action | The action type performed. |
| Success | Whether the action was successful or not. |
| FilesInDirectory | With the "FilesInDirectory" action, an array containing all the names of the files contained in the specified directory. |
| FilesInDirectoryCount | For the "FilesInDirectory" action, the number of files contained in the specified directory. |

![FTPresultsset](https://github.com/happy-geeks/wiser-task-scheduler/assets/15887825/c90b9c4d-480c-453e-9bcd-a6e98c845562)

## Examples
### FTPS upload

An FTP that uploads a file to an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Upload</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>C:\temp\file.txt</From>
	<To>/ftps/file.txt</To>
</Ftp>
```

### SFTP upload

An FTP that uploads a file a an SFTP server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Sftp</Type>
	<Action>Upload</Action>
	<Host>192.168.120.48</Host>
	<Port>2222</Port>
	<User></User>
	<Password></Password>
	<From>C:\temp\file.txt</From>
	<To>/ftps/file.txt</To>
</Ftp>
```

### Upload body

An FTP that uses a body action to generate a file and uploads it to an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Upload</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<To>/ftps/body-file.txt</To>
	<Body>
		<ContentType>text/plain</ContentType>
		<BodyParts>
			<BodyPart>
				<Text>Test file.</Text>
			</BodyPart>
		</BodyParts>
	</Body>
</Ftp>
```

### Upload all files in folder

An FTP that uploads all files in a folder to an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Upload</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>C:\WTS configurations\upload</From>
	<To>/ftps/</To>
	<AllFilesInFolder>true</AllFilesInFolder>
</Ftp>
```

### Download

An FTP that downloads a file from an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Download</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>/ftps/file.txt</From>
	<To>C:\temp\file.txt</To>
</Ftp>
```

### Download all files in folder

An FTP that downloads all files in a folder from an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Download</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>/ftps/</From>
	<To>C:\WTS configurations\download</To>
	<AllFilesInFolder>true</AllFilesInFolder>
</Ftp>
```

### Get the names of all files in a folder

An FTP that retrieves all the names of files in a folder on an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>FilesInDirectory</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>/ftps/</From>
</Ftp>
```

### Delete files from an FTPS server

An FTP that deletes a file on an FTPS server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Delete</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>/ftps/file.txt</From>
</Ftp>
```

### Delete files after download

An FTP that downloads all files in a folder from an FTPS server and then deletes the files on the server.

```
<Ftp>
	<TimeId>1</TimeId>
	<Order>1</Order>
	<Type>Ftps</Type>
	<Action>Download</Action>
	<Host>localhost</Host>
	<Port>21</Port>
	<User></User>
	<Password></Password>
	<From>/ftps/</From>
	<To>C:\WTS configurations\download</To>
	<AllFilesInFolder>true</AllFilesInFolder>
	<DeleteFileAfterAction>true</DeleteFileAfterAction>
</Ftp>
```

------------------------------------------------------


### 

```

```


| Property name | Mandatory | Default value | Explaination |
| ------ | ------ | ------ | ------ |
|  |  |  |  |

| Property name | Explaination |
| ------ | ------ |
|  |  |