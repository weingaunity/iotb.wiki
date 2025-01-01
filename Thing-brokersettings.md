```javascript
brokerhost="<yourbrokerhostaddress>";
writeEMails2DB=false;
regemails=ramVar("registeredemailaddresses",{
});

isAdmin=containsString("iotadmin,admin2,admin3", sessionuser);

if (action=="init")
{
  if (defined(db.registeredemailaddresses))
  {
    regemails=db.registeredemailaddresses;
  }
  sendEMail({tousers:["iotadmin"],subject:"IoT-Broker Restarted",message:{text:"Server Restart or BrokerSettings-change. "+now()+"  "+now("%YYYY%MM%DD-%hh:%mm")}});
}

if (action=="broker")
{
  links={
    wiki:"https://github.com/weingaunity/iotb/wiki",
  };
  res=links[value];
}

// #####################################
// remove deleted email subscriptions
// #####################################
foreach(thingname in regemails)
{
  foreach(entry in regemails[thingname])
  {
    if (!defined(entry.timestamp)) entry.timestamp=unixtime;
    if ((entry.token!=entry.validatedtoken && ((entry.timestamp+10*60*1000)<unixtime))
       || (entry.token==entry.deletedtoken))
    {
      removeFromArray(regemails[thingname],entry);
      writeEMails2DB=true;
    }
  }
}
if (action=="thing")
{
  if (name=="registeremail" && defined(value))
  {
    // #######################################################
    // a thing tries to subscribe an email address to a topic
    // callThing("brokersettings","registeremail",{email:"xxx@yyy.zz", topic:"topic1"})
    // #######################################################
    if (defined(value.email) && defined(value.topic))
    {
      registered=false;
      if (defined(regemails[from]))
      {
        foreach(entry in regemails[from])
        {
          if (entry.topic==value.topic && entry.email==value.email)
          {
            registered=true;
            res={msg:"E-Mail already registered. Waiting for email validation!", emailsent:false};
            if (entry.token==entry.validatedtoken)
            {
              res={msg:"E-Mail already subscribed!", emailsent:false};
            }
          }
        }
      }
      if (registered==false)
      {
        if(!defined(regemails.brokersettings))
        {
          regemails.brokersettings=[];
        }
        // make dummy entry to enable sendEMail to a arbitrary email
        pushArray(regemails.brokersettings,{topic:"register",email:value.email,token:"1234",validatedtoken:"1234",deletedtoken:"",timestamp:unixtime});
        token="x"+random(0,999)+"w"+random(0,999)+"d"+random(0,999)+"s"+random(0,999);
        validatevalue=toBase64(toCharCodes(toJson({email:value.email, topic:value.topic, thing:from,token:token})));
        if (!defined(regemails[from])) regemails[from]=[];
        pushArray(regemails[from],{topic:value.topic,email:value.email,token:token,validatedtoken:"",deletedtoken:"",timestamp:unixtime});
        sendEMail({
          totopics:["register"],
          subject:"Validate Subscription to Topic "+value.topic+" of Thing "+from,
          message:{
            html:"<p>To validate the subscription to topic <b>"+
                 value.topic+"</b> of thing <b>"+from+
                 "</b> open following link: </p><p><a href=\"http://"+brokerhost+"/thing/brokersettings/validateemail?value=%22"+validatevalue+"%22\">Validate now via HTTP!</a></p><p><a href=\"https://"+brokerhost+"/thing/brokersettings/validateemail?value=%22"+validatevalue+"%22\">Validate now via HTTPS!</a></p>"
          }
        });
        // remove dummy entry to enable sendEMail
        popArray(regemails.brokersettings);
        res={msg:"E-Mail sent with a validation-link for this subscription!", emailsent:true};
        writeEMails2DB=true;
      }
    }
  }  
}
if (action=="http")
{
  if (name=="mailunsubscribe" && defined(value))
  {
    val=fromJson(fromCharCodes(fromBase64(value)));
    res="E-Mail validation failed!";
    if (defined(regemails[val.thing]))
    {
      foreach(entry in regemails[val.thing])
      {
        if (entry.topic==val.topic && entry.email==val.email && entry.token==val.token)
        {
          entry.deletedtoken=val.token;
          writeEMails2DB=true;
          res="<p>E-Mail <b>"+entry.email+"</b> unsubscribed from topic <b>"+val.topic+"</b>!</p>";
          restype="html";
        }
      }
    }
  }
  if (name=="mailsubscriptions")
  {
    if (defined(value.email))
    {
      msg="";
      foreach(thingn in regemails)
      {
        foreach(entry in regemails[thingn])
        {
          if (entry.email==value.email && entry.token==entry.validatedtoken && entry.token!=entry.deletedtoken)
          {
            deletevalue=toBase64(toCharCodes(toJson({thing:thingn, email:entry.email, topic:entry.topic, token:entry.token})));
            msg=msg+"<p>"+thingn+"/ "+entry.topic+": [<a href=\"http://"+brokerhost+"/thing/brokersettings/mailunsubscribe?value=%22"+deletevalue+"%22\">Unsibscribe HTTP</a>]</p>";
          }
        }
      }
      pushArray(regemails.brokersettings,{topic:"sendsubscriptions",email:value.email,token:"1234",validatedtoken:"1234",deletedtoken:"",timestamp:unixtime});
      sendEMail({
        totopics:["sendsubscriptions"],
        subject:"List of Subscriptions",
        message:{
          html:"<p>This e-mail address is subscribed to Thing/Topic:</p>"+msg
        }
      });
      popArray(regemails.brokersettings);
      res="<p>E-Mail with subscriptionslist was sent!</p>";
      restype="html";
    }
  }
  if (name=="validateemail" && defined(value))
  {
    val=fromJson(fromCharCodes(fromBase64(value)));
    res="E-Mail validation failed!";
    if (defined(regemails[val.thing]))
    {
      foreach(entry in regemails[val.thing])
      {
        if (entry.topic==val.topic && entry.email==val.email && entry.token==val.token)
        {
          entry.validatedtoken=val.token;
          writeEMails2DB=true;
          res="<p>E-Mail <b>"+entry.email+"</b> validation successful!</p>";
          restype="html";
        }
      }
    }
  }
  
  if (name=="favorites")
  {
    res={
     type:"favorites",
     title:"Favorites",
     hint:"Some hints...",
     titleimagewidth:"220px",
     titleimage:" data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQABAAD/4QlERXhpZgAASUkqAAgAAA....",
     list:[
       {label: "IoT-Broker WIKI", description:"GitHub WIKI of the IoT-Broker", href:"https://github.com/weingaunity/iotb/wiki"}
     ]
    };
    if(isAdmin==true)
    {
      pushArray(res.list, {
        label: "Admin Tools", 
        description: "Create users, changechange password.",
        href:"/website/admintools/index.html"
      });
    }
    if (defined(sessionuser))
    {
      pushArray(res.list, {
        label: "Logged in", 
        description: "This entry is shown, because you are logged in as "+sessionuser,
        href:"https://...."
      });      
    }
  }
}


if(writeEMails2DB==true)
{
  writeDB("registeredemailaddresses",regemails);
}
```