My aim was to load list of dynamic objects into JavaScript variable on View load. These list of dynamic objects are loaded from database through Oak dynamic repository and saved in ViewBag or ViewData. 

I was facing problem in converting collection of dynamic objects from Oak dynamic repository to a proper JSON list of objects.

I was able to do it with the following code

Controller:
`_**    ViewData["NextSteps"]=DynamicToJson.Convert(nextStepRepo.All()):**_`

View:
    `_**var nextSteps=JSON.parse(@Html.Raw(Json.Encode(ViewData["NextSteps"])));**_`

Hope this information will be helpful to someone.

Regards,
Afroz.
