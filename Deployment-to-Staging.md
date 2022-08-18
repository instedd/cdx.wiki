In the [Rancher for Instedd](https://rancher.instedd.org/login).

Upgrade the `db-migrate` container by clicking this icon:
![image](https://user-images.githubusercontent.com/25181052/185442277-469df85e-2dd1-403b-8754-52c6adbb27e4.png)

Within the `db-migrate` container, you can check the Logs to see if everything went right:
![image](https://user-images.githubusercontent.com/25181052/185442452-5b72b979-286f-4b3b-a416-43f26b197041.png)

The logs will show something like this

![image](https://user-images.githubusercontent.com/25181052/185442533-9ae85d09-a471-4063-8200-5ff3fd5b931c.png)

If you don't see any errors after the `Not a git repository` message, that means it went OK.  Otherwise you'll see errors and rollbacks.
If there were no errors, you can finish the upgrade.
![image](https://user-images.githubusercontent.com/25181052/185443171-793cc371-0b27-4cb1-b5ba-be366a35ca65.png)


After updating the `db-migrate` service, and making sure there were no errors, you should update the following:
1. ftp-monitor
2. sidekiq
3. web

![image](https://user-images.githubusercontent.com/25181052/185443877-8f11e803-2bf8-4c1b-a34c-1097324f9644.png)

 