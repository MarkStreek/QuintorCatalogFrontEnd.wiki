The borrow request is a simple page where (1) a user can be chosen from a dropdown and (2) a device can be chosen from a dropdown. Additionally some text could be added to the request.

The users and devices are retrieved from the back end with a simple fetch request to the right endpoint. With this data, the dropdowns are filled and some first line checking is being done when the user clicks on the borrow button.

A device can't be borrowed twice, so when a user tries to borrow a device that is already borrowed, the notification will be set to error and right message.

After checking, a simple request is being sent to the back end to add a borrow request. This request consists of the user and deviceID and some additional text. 

```json
{
   "userName": "user",
   "deviceId": "1",
   "text": "I need this"
}
```

The borrow status page is quite the same as the `Devices` table page. The borrow requests are fetched from the back end endpoint and placed in the table.

If the status of the requests is `waiting for approval`, the `approve` button will be shown in the overview modal. The `delete` button will always be shown.

When a user clicks on the `approve` button, a request will be sent to the back end to approve the request. The request consists of the requestID in the url.

```http
POST http://localhost:8080/borrow/approve/1
```

For deleting a request, the same principle is used. 

```http
POST http://localhost:8080/borrow/delete/1
```

For approving, the request will be checked for CTO role. If the user is not a CTO, the request will be denied. Of course, `setMessage` will be set and `setIsError` will be set to true.