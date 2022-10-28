## Modal Popup

### Description

- Modal popup is a good way to interact with the end users. You can use Modals for sign ups, displaying notifications/alerts, action conformation and handling register and login forms.
- Our modal will be generic which means you will be free to use it for whatever purpose you'd like. Here you can use it as conformation modal for delete operation.
We can easily create the popup modal by setting some attribute values in below line of code. It calls the script written in delete.js, which is used to create a MModal Popup from HTML that renders in the browser.

```bash
<a class="btn btn-sm btn-danger delete"
  data-bs-toggle="modal" data-bs-target="#deleteModal"
  data-id="@item.EventId"
  data-controller="Event"
  data-action="DeleteEvent"
  data-label="Delete Event"
  data-body-message="Are you sure to delete this Event record?"
  data-action-url="@(@Url.Action("DeleteEvent","Event", new {eventId=@item.EventId}))">
  Delete <i class="fas fa-trash alt"></i>
</a>
```
Here's how it looks like when we click on button:

![DeleteEventPopup1](https://user-images.githubusercontent.com/88362571/198540442-1fb64097-06cf-43ce-8450-f62158baea6f.png)

- First, we have a simple button which, when clicked on, triggers the modal to open. Then we have the modal's parent container which houses the modal. Finally, we have the content that will go inside the modal, plus a close button.

![DeleteEventSuccess](https://user-images.githubusercontent.com/88362571/198540557-cad6b08f-7923-4a4c-8249-330cea375ad6.png)