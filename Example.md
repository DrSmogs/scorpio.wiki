# Current Programme

### 1. Get Request
`<iq type = “get”`
`from = “requester@fcebugz.com/resource”`
`to = “responder@fcebugz.com/resource”`
`id = “anygeneratedid”`
`xmlns = “jabber:client” >`
`<current_programme xmlns = “foxtel:iq”>`
`</current_programme >`
`</iq>`

### 2. Get Response
`<iq type = “result”`
`from = “responder@fcebugz.com/resource”`
`to = “requester@fcebugz.com/resource”`
`id = “anygeneratedid”`
`xmlns = “jabber:client” >`
`<current_programme xmlns = “foxtel:iq”>`
`<programme>`
`<starttime>2012.05.18.09:30:00</starttime>`
`<eventlength>3600</eventlength>`
`<genre>Documentary</genre>`
`<parentalratingbits>00001000</parentalratingbits>`
`<eventname>Weaponology</eventname>`
`<synopsys> Lots a guns and big boys toys</synopsys>`
`</programme>`
`</current_programme>`
`</iq>`

### 3. Get Error
`<iq type = “result”`
`from = “responder@fcebugz.com/resource”`
`to = “requester@fcebugz.com/resource”`
`id = “anygeneratedid”`
`xmlns = “jabber:client” >`
`<current_programme xmlns = “foxtel:iq”>`
`<error>not_implemented</error>`
`</current_programme>`
`</iq>`