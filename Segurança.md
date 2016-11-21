## DRM
### Contrato iOS
###### Swift
```swift
// e.g. http://sambatech.stage.ott.irdeto.com/services/CreateSession?CrmId=sambatech&UserId=smbUserTest
var req = URLRequest(url: URL(string: "create_session_url")!)

req.httpMethod = "POST"
req.addValue("app@sambatech.com", forHTTPHeaderField: "MAN-user-id")
req.addValue("c5kU6DCTmomi9fU", forHTTPHeaderField: "MAN-user-password")

irdetoRequest = ValidationRequest(req) { (media: SambaMedia, response: Data?) in
	guard let data = response,
		let media = media as? SambaMediaConfig
		else { return }

	let xml = XMLParser(data: data)
	xml.delegate = XmlToDrmDelegate(media)
	xml.parse()
}
...
class XmlToDrmDelegate : NSObject, XMLParserDelegate {
	let media: SambaMediaConfig

	init(_ media: SambaMediaConfig) {
		self.media = media
	}

	func parser(_ parser: XMLParser, didStartElement elementName: String, namespaceURI: String?, qualifiedName qName: String?, attributes attributeDict: [String: String] = [:]) {
		if elementName == "Session",
			let sessionId = attributeDict["SessionId"],
			let ticket = attributeDict["Ticket"],
			let drm = media.drmRequest {
			drm.urlParam["SessionId"] = sessionId
			drm.urlParam["Ticket"] = ticket
		}
	}
}
```
###### Objective-C
```objective-c
// e.g. http://sambatech.stage.ott.irdeto.com/services/CreateSession?CrmId=sambatech&UserId=smbUserTest
NSURL* url = [[NSURL alloc] initWithString:@"create_session_url"];
NSMutableURLRequest* req = [[NSMutableURLRequest alloc] initWithURL:url];

[req setHTTPMethod:@"POST"];
[req addValue:@"app@sambatech.com" forHTTPHeaderField:@"MAN-user-id"];
[req addValue:@"c5kU6DCTmomi9fU" forHTTPHeaderField:@"MAN-user-password"];
...
```
## Jailbreak
Permite bloquear a reprodução da mídia em dispositivos com _jailbreak/rooted_.
### iOS
###### Swift
```swift
media.blockIfRooted = true
```