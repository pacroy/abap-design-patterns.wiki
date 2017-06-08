# Model-View-Controller (MVC)

> If you are building a GUI-based application, MVC can isolate the application logic.

- If you were to learn a single design pattern and use it for the rest of your life, it would be MVC.
- Traditional MVC suggests an approach where you divide your application into three pieces:

| Component | Description | Example |
| --- | --- | --- |
| Model | Class(es) that contain your application logic. | Backend classes in Transaction SE24 |
| View | Class(es) that contain your GUI-related stuff.  | SAP List Viewer (ALV) grid, Web Dynpro ABAP components |
| Controller | The client application that binds the model and view together. | Executable application in Transaction SE38. |

## Case Study

### Before

| Name | Type | Description |
| --- | --- | --- |
| ZDESIGNP_MVC_1 | PROG | Program without MVC |

### After

| Name | Type | Description |
| --- | --- | --- |
| ZDESIGNP_MVC_2 | PROG | Controller program |
| ZCL_DESIGNP_MVC | CLAS | Model class |