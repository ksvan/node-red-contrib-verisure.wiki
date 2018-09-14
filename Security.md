Please note that the config node needs verisure credentials to log on and fetch sites and overview.
Node-red stores this as protected credentials. You can generate your own key for nodered encryption and this will be used on next start.
You should also consider using a separate verisure user and not your default with full admin. Verisure does allow for configuration of limited users with read only. User must be enabled for app/mypage access.
Not all user configs are tested, so consider this if running into issues

Also have a look at [Node-red security setup page](https://nodered.org/docs/security#usernamepassword-based-authentication)

