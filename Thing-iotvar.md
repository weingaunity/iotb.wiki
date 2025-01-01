This iotvar thing provides a simple service where arbitrary applications can read and write values via http and/or websockets.
In addition, if an email is subscribed to the topic with the same name like the variable, then the received value is forwarded as an email too.

Write a value to the variable with the name `mytestvar`:

`
http://<yourhost>/thing/iotvar/mytestvar?value=123
`

Read the value of the variable with the name `mytestvar`:

`
http://<yourhost>/thing/iotvar/mytestvar
`

Open a websocket connection:

`
ws://<yourhost>/thing/iotvar/mytestvar
`


```javascript
ram=ramVar("___debug",{});
if (action=="http")
{
  if (name=="subscribeemail")
  {
    res="Invalid input";
    if (defined(value) && defined(value.email) && defined(value.topic))
    {
      res=callThing("brokersettings","registeremail",{email:value.email, topic:value.topic});
    }
  }
}
if (action=="http" || action=="thing")
{
  x=ramVar(name,0);
  ram.test=value;
  if (defined(valueraw)) x=valueraw;
  if (defined(value))
  {
    x=value;
    ids=getWebSocketIDs();
    tags=[];
    foreach(id in ids)
    {
      pushArray(tags,[name+"_"+id]);
    }
    sendWebSocket(value,tags);
    sendEMail({totopics:[name],subject:"IoT Message: "+name, message:{text:toJson(value)}});
  }
  res=x;
}
if (action=="websocket")
{
  if (defined(value))
  {
    x=ramVar(name,0);    
    x=value;
    ids=getWebSocketIDs();
    removeFromArray(ids,getWebSocketID());
    tags=[];
    foreach(id in ids)
    {
      pushArray(tags,[name+"_"+id]);
    }
    sendWebSocket(value,tags);
  }
  else
  {
    setWebSocketTags([name+"_"+getWebSocketID()]);
  }
}
```