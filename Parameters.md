Several URL components may be exposed to injection vulnerability though the input parameters like the query string are the most common 🎯targets.

The target parameter can be identified easily and manually depending on your security knowledge, however `💉jSQL` can also locate the vulnerability automatically.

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