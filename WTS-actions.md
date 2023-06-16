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




### 

```

```

| Property name | Explaination |
| ------ | ------ |
|  |  |