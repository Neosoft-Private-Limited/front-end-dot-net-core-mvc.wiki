
## Description

Transmitting a file from your computer to another computer. "File upload" is essentially the same term as "upload," because most of the time data are transmitted as a structural unit known as a "file."

The upload control checks the file extension as well as the limitation of file size. This validates the control before uploading the file from the client side and shows the warning message to the end-user using JavaScript.

- So to see the Modal Popup first you need to go to File Upload section which is inside file Operations module.

![fileUploadComponent](https://user-images.githubusercontent.com/87525401/199916285-1af22b91-1998-4258-b686-ab967a12fdb5.png)

**Here you can upload the file.**

![FileUpload](https://user-images.githubusercontent.com/87525401/199916383-96251764-672d-43c8-8e4e-fc194d6df958.png)

Initially as you didn't added any files to upload, the upload button is disabled.

- After selecting a file to upload it apply some client side validations.

**_We have validation for Size and File Type_**
- When you select file greater then 1MB. it shows error message as bellows:

![fileUploadSizeError](https://user-images.githubusercontent.com/88362571/199823826-6442d86b-bb47-4c3d-8408-70e3516e26b4.png)

-When you select file with unsupported Files extension then it shows error message as bellows:

![fileUploadExtensionError](https://user-images.githubusercontent.com/88362571/199823825-1f79912a-5f96-4e86-b6f1-7557b294c086.png)

**As we added the file the upload button is enabled.**

![fileUploadAccepted](https://user-images.githubusercontent.com/88362571/199823822-f2fffe2c-9496-47c7-a615-5db9d352028d.png)

**After the file is uploaded successfully the link is added to download or delete the uploaded file.**
So it will looks like as follows after successfully uploading file by using file upload control.

![fileUploadSucccess1](https://user-images.githubusercontent.com/88362571/199823832-0e3bec53-e06d-4e35-b356-293f6e90a857.png)

By clicking on file name you can able to download the uploaded file.
![fileUploadSucccess](https://user-images.githubusercontent.com/88362571/199823828-0a4b8be3-5757-455b-88be-b57b9a2cce1a.png)
