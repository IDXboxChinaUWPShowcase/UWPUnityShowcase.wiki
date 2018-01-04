现在，您已经创建了一个具有完整 Xbox Live 功能的 title，接下来您需要在 Dev Center 进行一些配置，然后将其发布到您的开发沙盒中以使配置生效。

### 配置

#### 1. [Featured stats and leaderboards](https://docs.microsoft.com/zh-cn/windows/uwp/xbox-live/leaderboards-and-stats-2017/player-stats-configure-2017)
在**Services** > **Xbox Live** 中找到 **Featured stats and leaderboards** 并且点击 **New** 来创建一个新的 featured stat。

![New Featured Stat](images/udc_featuredStat.png)

然后点击 **Save**，你将看到 stat 出现在列表中。

![All Featured Stats](images/udc_allFeaturedStats.png)

> Note: 对 ID@Xbox 计划而言，您必须至少指定3个 featured stats。

#### 2. [Achievements](https://docs.microsoft.com/zh-cn/windows/uwp/xbox-live/achievements-2017/achievements-in-udc)
在 **Services** > **Xbox Live** > **Achievements** 中，点击 **New Achievement**。

![New Achievement](images/udc_newAchievement.png)

然后点击 **Save**，您将会看到新的成就出现在列表中。

![All Achievements](images/udc_allAchievements.png)

> Note: 您必须至少指定10个成就。

#### 3. [Rich Presence](https://docs.microsoft.com/zh-cn/windows/uwp/xbox-live/social-platform/rich-presence-strings/rich-presence-strings-configuration)
TODO

### [[发布服务配置|Pre‐coding Preparation(CN)#将-xbox-live-配置发布到测试环境]]
回到 **Services** > **Xbox Live**，点击 **Test** 来发布您的更改。您还可以点击 **Test** 按钮下的链接来比较沙盒中当前配置文件和已发布配置文件。

![UDC publish](images/udc_id@xbox_publish.png)

发布完成后，发布状态将变为 "Success"。

![UDC publish success](images/udc_id@xbox_publish_success.png)

### 下一步: [[在 Unity 中开发|Develop in Unity(CN)]]