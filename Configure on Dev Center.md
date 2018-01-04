Now you have created a full Xbox Live enabled title, next you will need to do some configurations on Dev Center and then publish them to your development sandbox to make the configurations effective.

### Configurations

#### 1. [Featured stats and leaderboards](https://docs.microsoft.com/windows/uwp/xbox-live/leaderboards-and-stats-2017/player-stats-configure-2017)
In **Services** > **Xbox Live** find **Featured stats and leaderboards** and click **New** to create a new featured stat.

![New Featured Stat](images/udc_featuredStat.png)

Then click **Save**, you will see the stat in list.

![All Featured Stats](images/udc_allFeaturedStats.png)

> Note: For ID@Xbox program, you must designate at least 3 featured stats.

#### 2. [Achievements](https://docs.microsoft.com/windows/uwp/xbox-live/achievements-2017/achievements-in-udc)
In **Services** > **Xbox Live** > **Achievements**, click **New Achievement**.

![New Achievement](images/udc_newAchievement.png)

Then click **Save**, you will see the achievement in list.

![All Achievements](images/udc_allAchievements.png)

> Note: You must designate at least 10 achievements.

#### 3. [Rich Presence](https://docs.microsoft.com/windows/uwp/xbox-live/social-platform/rich-presence-strings/rich-presence-strings-configuration)
TODO

### [[Publish Service Configuration|Pre‐coding Preparation#publish-xbox-live-configuration-to-the-test-environment]]
Go back to **Services** > **Xbox Live**, click **Test** to publish changes. You can also click the link below **Test** button to compare configuration documents between the working view and published view of this sandbox.

![UDC publish](images/udc_id@xbox_publish.png)

Once the publish is done, publish status will turn to "Success".

![UDC publish success](images/udc_id@xbox_publish_success.png)

### Next Step: [[Develop in Unity]].