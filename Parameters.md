Several URL components can be exposed to injection vulnerabilities though input param like the query string is a common 🎯target.

Any target param can be identified easily and manually depending on your security knowledge, however `💉jSQL` can also find  the vulnerability automatically.

## Path
```python
http://localhost:8080/path/🎯/suffix
```
## Query
```python
http://localhost:8080/path/endpoint?target=🎯&param=value
```
## Request
```python
POST http://localhost:8080/path/endpoint
body> target=🎯&param=value
```
## Header
```python
http://localhost:8080/path/endpoint
headers> Target: 🎯
Param: value
```
## Cookie
```python
http://localhost:8080/path/endpoint
headers> Cookie: target=🎯; param=value
```
## JSON
```python
http://localhost:8080/path/endpoint
body> {
  "target": "🎯",
  "param": "value"
}
```
## SOAP
```python
http://localhost:8080/path/endpoint
body> <soapenv:Envelope>
  <soapenv:Header/>
  <soapenv:Body>
    <gs:method>
      <gs:target>🎯</gs:target>
      <gs:param>value</gs:param>
    </gs:method>
  </soapenv:Body>
</soapenv:Envelope>
```
___
<div align=right>Previous topic: [[SQL Engine]], Next topic: [[Preferences]]</div>