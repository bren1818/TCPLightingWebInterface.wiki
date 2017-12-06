This page is for reference material for developers who want to issue messages directly to the bridge.

GWAccountGetExtras

`$CMD = "cmd=AccountGetExtras&data=<gip><version>1</version><token>".TOKEN."</token></gip>";`

GWGatewayGetInfo

`$CMD = "cmd=GatewayGetInfo&data=<gip><version>1</version><token>".TOKEN."</token></gip>";`

GWRoomGetList

`$CMD = "cmd=RoomGetList&data=<gip><version>1</version><token>".TOKEN."</token></gip>";`

GWSceneGetList

`$CMD = "cmd=SceneGetList&data=<gip><version>1</version><token>".TOKEN."</token><bigicon>1</bigicon></gip>";`

GWSceneGetListDetails

`$CMD = "cmd=SceneGetListDetails&data=<gip><version>1</version><token>".TOKEN."</token><bigicon>1</bigicon></gip>";`

Get State of System

`$CMD = "cmd=GWRBatch&data=<gwrcmds><gwrcmd><gcmd>RoomGetCarousel</gcmd><gdata><gip><version>1</version><token>".TOKEN."</token><fields>name,image,imageurl,control,power,product,class,realtype,status</fields></gip></gdata></gwrcmd></gwrcmds>&fmt=xml";`

UserGetListDefaultRooms

`$CMD = "cmd=GWRBatch&data=<gwrcmds><gwrcmd><gcmd>UserGetListDefaultRooms</gcmd><gdata><gip><version>1</version><token>".TOKEN."</token><fields>name,image,imageurl,control,power,product,class,realtype,status</fields></gip></gdata></gwrcmd></gwrcmds>&fmt=xml";`

UserGetListDefaultColors

`$CMD = "cmd=GWRBatch&data=<gwrcmds><gwrcmd><gcmd>UserGetListDefaultColors</gcmd><gdata><gip><version>1</version><token>".TOKEN."</token><fields>name,image,imageurl,control,power,product,class,realtype,status</fields></gip></gdata></gwrcmd></gwrcmds>&fmt=xml";`

SceneGetList

`$CMD = "cmd=GWRBatch&data=<gwrcmds><gwrcmd><gcmd>SceneGetList</gcmd><gdata><gip><version>1</version><token>".TOKEN."</token><fields>bigicon,detail,imageurl</fields><islocal>1</islocal></gip></gdata></gwrcmd></gwrcmds>&fmt=xml";`

Run Scene

`$CMD = "cmd=SceneRun&data=<gip><version>1</version><token>".TOKEN."</token><sid>".$SCENEID."</sid></gip>";`

Scene Off (deactivate)

`$CMD = "cmd=SceneRun&data=<gip><version>1</version><token>".TOKEN."</token><sid>".$SCENEID."</sid><val>0</val></gip>";`

Scene On (activate)

`$CMD = "cmd=SceneRun&data=<gip><version>1</version><token>".TOKEN."</token><sid>".$SCENEID."</sid><val>1</val></gip>";`

Delete Scene

`$CMD = "cmd=SceneDelete&data=<gip><version>1</version><token>".TOKEN."</token><sid>".$SCENEID."</sid></gip>";`


Device On

`$CMD = "cmd=DeviceSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><did>".$DEVICE_ID."</did><value>1</value></gip>";`

Device Off

`$CMD = "cmd=DeviceSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><did>".$DEVICE_ID."</did><value>0</value></gip>";`

Device Dim Bulb

`$CMD = "cmd=DeviceSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><did>".$DEVICE_ID."</did><value>".$brightness."</value><type>level</type></gip>";` 

Room Dim

`$CMD = "cmd=RoomSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><rid>".$ROOM_ID."</rid><value>".$brightness."</value><type>level</type></gip>";`

Room Off

`$CMD = "cmd=RoomSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><rid>".$UID."</rid><value>0</value><type>level</type></gip>";`

Room On
`$CMD = "cmd
=RoomSendCommand&data=<gip><version>1</version><token>".TOKEN."</token><rid>".$UID."</rid><value>1</value></gip>";`

These various commands would be sent via curl to the bridge via a function like so:

`function getCurlReturn($postDataString){`
	`$URL = SCHEME."://".LIGTHING_URL.":".LIGHTING_PORT.API_PATH;`
	
	`$ch = curl_init();`
	`curl_setopt($ch, CURLOPT_URL, $URL);`
	`curl_setopt($ch, CURLOPT_POST, true);`
	`curl_setopt($ch, CURLOPT_POSTFIELDS, $postDataString);`
	`if (SCHEME == 'https') {`
		`curl_setopt($ch, CURLOPT_SSL_VERIFYPEER, false);`
		`curl_setopt($ch, CURLOPT_SSL_VERIFYHOST, 0);`
	`}`

	`curl_setopt($ch, CURLOPT_RETURNTRANSFER, true);`
	
	`$result = curl_exec($ch);`
	
	`curl_close($ch);`
	
	`return $result;`
`}`

This will return an XML responnse which you can convert to an array or json via a function like so:

`function xmlToArray($string){`
	`$xml = simplexml_load_string($string);`
	`$json = json_encode($xml);`
	`$array = json_decode($json,TRUE);`
	
	`return $array;`
`}`
 



