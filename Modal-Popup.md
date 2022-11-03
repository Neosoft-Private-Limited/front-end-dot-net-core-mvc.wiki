## Description

- Modal popup is a good way to interact with the end users. You can use Modals for sign ups, displaying notifications/alerts, action conformation and handling register and login forms.
- Our modal will be generic which means you will be free to use it for whatever purpose you'd like. Here you can use it as conformation modal for delete operation.
We can easily create the popup modal by setting some attribute values in below line of code. It calls the script written in delete.js, which is used to create a Modal Popup from HTML that renders in the browser.

```bash

 <a class="btn btn-sm btn-danger delete"
 data-bs-toggle="modal" data-bs-target="#deleteModal"
 data-id="@item.EventId"
 data-controller="Event"
 data-action="DeleteEvent"
 data-label="Delete Event"
 data-action-Type="DELETE"
 data-body-message="Are you sure to delete this Event record?"
 data-action-url="@(@Url.Action("DeleteEvent","Event", new {eventId=@item.EventId}))">
 Delete <i class="fa fa-trash alt"></i>
</a>

```

**Some attributes that we need to set as follows:**
1.  data-id : Unique Id of record on which we need to perform sole operation.
2.  data-controller: specific Controller name 
3.  data-action : Action name form the controller that we want to call/perform.
4.  data-label : Provide label for Modal.
5.  data-action-Type: Type of action that you want to perform.(eg: DELETE)
6.  data-body-message: Provide message for display in modal body.
7.  data-action-url: Specify the Url with path for action method which contains controller name, specific action name and route values.


**Here's how it looks like when we click on button:**

- So to see the Modal Popup first you need to go to Event section.

![GenericModal1](https://user-images.githubusercontent.com/88362571/199811724-71b525ee-61ea-40b5-ad5d-36114ff02db2.png)

- Click on Delete Button.

![GenericModal2](https://user-images.githubusercontent.com/88362571/199811761-544088a2-a63d-4dea-bc48-49fac2730d43.png)

- First, we have a simple button which, when clicked on, triggers the modal to open. Then we have the modal's parent container which houses the modal. Finally, we have the content that will go inside the modal, plus a close button.
![GenericModalPopup](https://user-images.githubusercontent.com/88362571/199811781-f7908572-abaa-48a5-a48c-5b42f22ce68a.png)

- If you want to delete record then click on Confirm button, otherwise click on cancel button to cancel the operation respectively.

![GenericModalPopupConfirm](https://user-images.githubusercontent.com/88362571/199811728-c39b3d7e-30ae-4a31-874d-92ff87c1d3e6.png)