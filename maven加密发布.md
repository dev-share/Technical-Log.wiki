1.注册一个 [Sonatype](https://issues.sonatype.org/secure/Signup!default.jspa)用户

2.创建一个发布构件的 Issue

3.pom.xml配置

`<profiles>`
    `<profile>`
        `<id>sonatype-oss-release</id>`
        `<build>`
	    `<plugins>`
                `<plugin>`
                `<groupId>org.apache.maven.plugins</groupId>`
                `<artifactId>maven-gpg-plugin</artifactId>`
                `<version>1.5</version>`
                `<executions>`
                    `<execution>`
                        `<phase>verify</phase>`
                        `<goals>`
                            `<goal>sign</goal>`
                        `</goals>`
                    `</execution>`
                `</executions>`
            `</plugin>`
          `</plugins>`
	`</build>`
   `</profile>`
`</profiles>`
`<distributionManagement>`
		`<!-- <repository>    `
	      	`<id>central</id>    `
	      	`<url>http://central.maven.org/maven2/</url>    `
	    `</repository> -->`
	    `<repository>    `
	      	`<id>Sonatype</id>    `
	      	`<!-- <url>https://oss.sonatype.org/content/repositories/releases/</url> -->`
	      	`<url>https://oss.sonatype.org/service/local/staging/deploy/maven2/</url>`
	    `</repository>`
	    `<snapshotRepository>`
	    	`<id>Sonatype</id>    `
	      	`<url>https://oss.sonatype.org/content/repositories/snapshots/</url> `
	    `</snapshotRepository>`
`</distributionManagement>`

注意profile/distributionManagement中ID部分，发布时使用

4.setting.xml

`<server>  `
    `<id>Sonatype</id>  `
    `<username>Sonatype账号</username>  `
    `<password>Sonatype密码</password>  `
`</server>`

id对应pom中distributionManagement的ID

4.下载 [Gpg4win](https://www.gpg4win.org/download.html)软件来生成密钥对

5.安装Gpg4win生产秘钥

1）gpg --version

2）gpg --gen-key   输入Sonatype用户名、邮箱、选择**(O)key**?O 

3）输入秘钥Passphase，记住秘钥发布使用

4）gpg --list-keys 查看加密key（秘钥后8位）

C:/Users/yi.zhang>gpg --list-keys

C:/Users/yi.zhang/AppData/Roaming/gnupg/pubring.kbx

---------------------------------------------------

pub   rsa2048 2017-11-09 [SC] [expires: 2019-11-09]
      647D43AD8D1F22F10D98FC021D85B2632C87E20A

uid           [ultimate] ukelink <yi.zhang@ucloudlin

sub   rsa2048 2017-11-09 [E] [expires: 2019-11-09]

pub   rsa2048 2017-11-10 [SC] [expires: 2019-11-10]
      A68D7924C3577D648C4115E065CFDF3B897F0364

uid           [ultimate] ukelink <yi.zhang@ucloudlin

sub   rsa2048 2017-11-10 [E] [expires: 2019-11-10]

5）上传秘钥

gpg --keyserver hkp://keyserver.ubuntu.com:11371 --send-keys 2C87E20A

gpg --keyserver hkp://pool.sks-keyservers.net --send-keys 897F0364

gpg --keyserver hkp://keyserver.ubuntu.com:11371 --send-keys 897F0364

gpg --keyserver hkp://pool.sks-keyservers.net --send-keys 2C87E20A

可以网络查看秘钥

6.发布jar包

mvn clean deploy -P sonatype-oss-release

-P后对应pom中profile的ID，然后弹出签名输入对应过期时间Passphase