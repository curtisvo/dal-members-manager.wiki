## Comelin
All members are both employees and volunteers

### List employees

Returns data including last log in.

> GET https://epiceriedal.comelin.com/admin/employe/list

### Disable employee 
not useful for us, we need to disable the client
> Envoyer le JSON avec l'ID de l'employ via un json via http post
> {"IdEmployee":"43","IsEnable":false} sur   https://epiceriedal.comelin.com/admin/employe/enable

### List clients

> GET https://epiceriedal.comelin.com/Api/Customers

### Disable client discount

I think we'll have to remove the client from the group "Membre"


## Mailchimp 
See https://mailchimp.com/developer/marketing/api/list-member-tags
and https://mailchimp.com/developer/marketing/guides/organize-contacts-with-tags/ on adding and removing tags from audience members


## Sagenda
See [Postman API doc](https://documenter.getpostman.com/view/3283093/SW7aXT2M?version=latest#1af7b900-4d23-48f9-aede-d2375dfe0977)
### Get bookings for date range 
> GET https://sagenda.net/api/v3/bookings/startDate/endDate?status=booked

