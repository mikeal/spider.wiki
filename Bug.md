/crawler/spider/node_modules/jsdom/lib/jsdom.js:84
  if (options.parsingMode === undefined || options.parsingMode === "auto") {
             ^

TypeError: Cannot read property 'parsingMode' of null
    at Object.exports.jsdom (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/node_modules/jsdom/lib/jsdom.js:84:14)
    at Spider._handler (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/main.js:178:26)
    at Request._callback (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/main.js:152:12)
    at Request.self.callback (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/node_modules/request/request.js:186:22)
    at emitTwo (events.js:106:13)
    at Request.emit (events.js:191:7)
    at Request.<anonymous> (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/node_modules/request/request.js:1081:10)
    at emitOne (events.js:96:13)
    at Request.emit (events.js:188:7)
    at IncomingMessage.<anonymous> (/Users/admin/Desktop/alexa/apps/Buddy/crawler/spider/node_modules/request/request.js:1001:12)
