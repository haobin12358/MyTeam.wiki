一、用户相关

1、注册

方法post，接口/users/register

params无

body:

{

	“Uname”:”xxx”,

	“Upwd”:”xxx”,

	“Utype”:”xxx”

}

正常返回体

{

	“status”:200,

	“messages”:”register is ok !”

}

异常返回体

1）数据库异常或系统异常

{

	"status":404,

	"status_code":404100,

	"messages":"System is abnormal !"

}

2）用户名重复

{

	"status":405,

	"status_code":405100,

	"messages":"Username is occupied !"

}

3）密码不合法

{

	"status":405,

	"status_code":405101,

	"messages":"The password is not valid !"

}

4）用户名不合法

{

	"status":405,

	"status_code":405102,

	"messages":"The username is not valid !"

}

2、登录

方法post，接口/users/login

params无

body:

{

	“Uname”:”xxx”,

	“Upwd”:”xxx”

}

正常返回体

{

	“status”:200,

	“messages”:{

		“Uid”:”xxx”,

		“message”:”login is ok !”

	}

}

异常返回体

1）数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

2）用户不存在

{

	"status":405,

	"status_code":405103,

	"messages":"User does not exist, please check username or register !"

}

3）密码错误

{

	"status":405,

	"status_code":405104,

	"messages":"Wrong password or username !"

}

二、个人信息

1、查看个人信息

方法get，接口/personal/findall

params:Uid

正常返回体

学生形态

{

	"status":200,

	"messages":{

		"message":"login is ok !",

		"body":{

			"Utype":100,//据此筛选

			"Sname":"xxx",

			"Sno":"xxx",

			"Suniversity":"xxx",

			"Sschool":"xxx",

			"Stel":"xxx",

			"Sgrade":2017,//可空

			"Ssex":201,//可空

			"STech":[

				{

					"STname":"xxx",

					"STlevel":1

				},

				{

					"STname":"xxx",

					"STlevel":5

				}

			],//可空（技能）

			"SCuse":[

				{

					"SCname":"xxx",

					"SCno":"xxx"

				},
	
				{

					"SCname":"xxx",

					"SCno":"xxx"

				}

			]//可空（竞赛简历）

		}

	}

}

教师形态

异常返回体

1）数据库异常或系统异常

{

	"status":404,

	"status_code":404102,

	"messages":"System is abnormal !"

}

2）无对应字段

{

	"status":502,

	"messages":{

		"message":"get bad messages",

		"body":{}

	}

}

2、新增个人信息

方法post，接口/personal/new

param：Uid

body

学生形态

{

	"Uid":100,

	"Sname":"xxx",

	"Sno":"xxx",

	"Suniversity":"xxx",

	"Sschool":"xxx",

	"Stel":"xxx",

	"Sgrade":2017,

	"Ssex":201

}

教师形态

异常返回体

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

3、新增技能

方法post，接口/personal/stech_new

{

	"Uid":"xxx",

	"STech":[

				{

					"STname":"xxx",

					"STlevel":1

				},

				{

					"STname":"xxx",

					"STlevel":5

				}

			]

}

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

技能名称不符合要求

{

	"status":405,

	"status_code":405105,

	"messages":"Skill name does not meet the requirements !"

}

4、新增竞赛简历

方法post，接口/personal/scuse_new

学生形态

{

	"Uid":"xxx",

	"SCuse":[

				{

					"SCname":"xxx",

					"SCno":"xxx"

				},
	
				{

					"SCname":"xxx",

					"SCno":"xxx"

				}

			]

}

教师形态

异常情况

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

竞赛名称不符合要求

{

	"status":405,

	"status_code":405105,

	"messages":"Competition name does not meet the requirements !"

}

5、修改个人信息

方法post，接口/personal/update

param：Uid

body

学生形态

{

	"Uid":100,

	"Sname":"xxx",

	"Sno":"xxx",

	"Suniversity":"xxx",

	"Sschool":"xxx",

	"Stel":"xxx",

	"Sgrade":2017,

	"Ssex":201

}

教师形态

异常返回体

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

6、修改个人技能

方法post，接口/personal/stech_update

{

	"Uid":"xxx",

	"STech":[

				{

					"STname":"xxx",

					"STlevel":1

				},

				{

					"STname":"xxx",

					"STlevel":5

				}

			]

}

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

技能名称不符合要求

{

	"status":405,

	"status_code":405105,

	"messages":"Skill name does not meet the requirements !"

}

7、修改个人竞赛简历

方法post，接口/personal/scuse_update

学生形态

{

	"Uid":"xxx",

	"SCuse":[

				{

					"SCname":"xxx",

					"SCno":"xxx"

				},	

				{

					"SCname":"xxx",

					"SCno":"xxx"

				}

			]

}

教师形态

异常情况

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

竞赛名称不符合要求

{

	"status":405,

	"status_code":405105,

	"messages":"Competition name does not meet the requirements !"

}

8、删除个人技能

方法delete，接口/personal/stech_delete

{

	"Uid":"xxx",

	"STech":[

				{

					"STname":"xxx",

					"STlevel":1

				},

				{

					"STname":"xxx",

					"STlevel":5

				}

			]

}

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

9、删除个人竞赛简历

方法delete，接口/personal/scuse_delete

学生形态

{

	"Uid":"xxx",

	"SCuse":[

				{

					"SCname":"xxx",

					"SCno":"xxx"

				},	

				{

					"SCname":"xxx",

					"SCno":"xxx"

				}

			]

}

教师形态

二、学生信息相关

1、查看学生信息列表

方法get，接口/students/list

param：Uid

正常返回体

[

	{

		"Sname":"xxx",

		"Sno":"xxx",

		"Suniversity":"xxx",

		"Sschool":"xxx",

		"Stel":"xxx",

		"Sgrade":2017,

		"Ssex":201

	},

	{

		"Sname":"xxx",

		"Sno":"xxx",

		"Suniversity":"xxx",

		"Sschool":"xxx",

		"Stel":"xxx",

		"Sgrade":2017,

		"Ssex":201

	}

]

异常返回体

数据库异常或系统异常

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

2、查看学生信息详情

方法get，接口/students/abo

param：Uid

正常body体

{

	"status":200,

	"messages":{

		"message":"login is ok !",

		"body":{

			"Utype":100,//据此筛选

			"Sname":"xxx",

			"Sno":"xxx",

			"Suniversity":"xxx",

			"Sschool":"xxx",

			"Stel":"xxx",

			"Sgrade":2017,//可空

			"Ssex":201,//可空

			"STech":[

				{

					"STname":"xxx",

					"STlevel":1

				},

				{

					"STname":"xxx",

					"STlevel":5

				}

			],//可空（技能）

			"SCuse":[

				{

					"SCname":"xxx",

					"SCno":"xxx"

				},	

				{

					"SCname":"xxx",

					"SCno":"xxx"

				}

			]//可空（竞赛简历）

		}

	}

}

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

三、教师信息相关

1、查看教师信息列表

方法get，接口/teachers/list

param：Uid

[

	{

		"Tname":"xxx",

		"Tno":"xxx",

		"Tuniversity":"xxx",

		"Tschool":"xxx",

		"Ttel":"xxx",

		"Ttime":3

	},

	{

		"Tname":"xxx",

		"Tno":"xxx",

		"Tuniversity":"xxx",

		"Tschool":"xxx",

		"Ttel":"xxx",

		"Ttime":3

	}

]

2、查看教师信息详情

方法get，接口/teachers/abo

param：Uid

正常body

{

	"Tname":"xxx",

	"Tno":"xxx",

	"Tuniversity":"xxx",

	"Tschool":"xxx",

	"Ttel":"xxx",

	"Ttime":3,

	"TCuse":[

		{

			"TCname":"xxx",

			"TCno":"xxx",

			"TCnum":1

		},

		{

			"TCname":"xxx",

			"TCno":"xxx",

			"TCnum":1

		}

	]

}

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

四、竞赛信息相关

1、查看竞赛信息列表

方法get，接口/competitions/list

param空

[

	{

		"Cname":"xxx",

		"Cno":1,

		"Clevel":1,

		"CStart":"xxx",

		"Cend":"xxxx"

	},

	{

		"Cname":"xxx",


		"Cno":1,

		"Clevel":1,

		"CStart":"xxx",

		"Cend":"xxxx"

	}

]

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

2、查看竞赛信息详情

方法get，接口/competitions/abo

param空

[

	{

		"Cname":"xxx",

		"Cno":1,

		"Clevel":1,

		"CStart":"xxx",

		"Cend":"xxxx",

		"Cmin":1,

		"Cmax":5,

		"Cown":"xxx",

		"Cabo":"xxxxxxxx"

	},

	{

		"Cname":"xxx",

		"Cno":1,

		"Clevel":1,

		"CStart":"xxx",

		"Cend":"xxxx",

		"Cmin":1,

		"Cmax":5,

		"Cown":"xxx",

		"Cabo":"xxxxxxxx"

	}

]

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

五、团队信息相关

1、我的团队

方法get，接口/team/myteam

param:User

正常情况

[

	{

		"Cname":"xxx",

		"Cno":123,

		"TEname":"xxx",

		"TEno":"xxx",

		"TEuse":0

	},

	{

		"Cname":"xxx",

		"Cno":123,

		"TEname":"xxx",

		"TEno":"xxx",

		"TEuse":0

	}	

]

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

2、其他团队

方法get，接口/team/teams

param:User

正常情况

[

	{

		"Cname":"xxx",

		"Cno":123,

		"TEname":"xxx",

		"TEno":"xxx",

		"TEuse":0

	},

	{

		"Cname":"xxx",

		"Cno":123,

		"TEname":"xxx",

		"TEno":"xxx",

		"TEuse":0

	}	

]

异常情况

{

	"status":404,

	"status_code":404101,

	"messages":"System is abnormal !"

}

六、组队相关
