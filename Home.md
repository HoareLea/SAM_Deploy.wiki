Welcome to the SAM_Deploy wiki!

## Installation Issue

If you experience installation issue and error on opening sth like:


`Object: SAMAnalyticalCreateConstruction (level 1)`
  `Exception has been thrown by the target of an invocation.`
  `TargetInvocationException`
`Object: SAMAnalyticalCreateConstruction (level 2)`
`{`
  `The type initializer for 'SAM.Analytical.ActiveSetting' threw an exception.`
  `TypeInitializationException`
`}`
`Object: SAMAnalyticalCreateConstruction (level 3)`
`{`
  `Exception has been thrown by the target of an invocation.`
  `TargetInvocationException`
`}`
`Object: SAMAnalyticalCreateConstruction (level 4)`
`{`
  `Method not found: 'Boolean Newtonsoft.Json.Linq.JObject.ContainsKey(System.String)'.`
  `MissingMethodException`
`}`

you need to check your settings in Rhino... please run:  
_GrasshopperDeveloperSettings command after opening Rhino and make sure that this box is off. Close Rhino and open again. 

![_GrasshopperDeveloperSettings](https://user-images.githubusercontent.com/26113670/108080673-08b63280-7068-11eb-8270-6f903a306cf2.png)

