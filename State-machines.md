State machine is a very usable pattern and it helps us to reduce number of bugs drammatically.
Before we start, you should have installed Tangible T4 editor.

Tangible T4 editor contains State machine diagram designer which we will parse with our T4 scripts in order to implement methods.

Firs thing you need to do is to create .tastate file (PurchaseOrderHeaderStateMachine.tastate file in AdventureWorks.Model project).

After file has been created, we need to setup few properties in that file (right click anywhere on white background -> properties)
* Description -> AdventureWorks.Model.PurchaceOrderHeaderStatusEnum (this is fully qualified enum which we will use to list all possible states)
* Name -> PurchaseOrderHeaderStateMachine (usually same as filename)

Once we setup these properties, we can start drawing states and connections between them.

Every state name must be same as name in Enum that we put in Description field.

Every connection between states must populate properties:
* Event - Method that will be fired when transition occurr. For example, PurchaseOrderHeaderInserted
* Event [Guard] - method name that will be exposed on API level. For example, Insert

Inside AdventureWorks.Model project we will add folowing attribute on PurchaseOrderHeader class:**[StateMachine("PurchaseOrderHeaderStateMachine", "AdventureWorks.Model.PurchaceOrderHeaderStatusEnum", "Status")]**

* PurchaseOrderHeaderStateMachine - name of file where we store diagram
* AdventureWorks.Model.PurchaceOrderHeaderStatusEnum - enum thta we use for our states
* Status - property name that state machine will update once state changes

We do similar things inside AdventureWorks.Interfaces service:

```cs
    [DefaultServiceBehaviour(DefaultImplementationEnum.EntityFramework, "purchaseOrderHeaders")]
    [StateMachine("PurchaseOrderHeaderStateMachine", "AdventureWorks.Model.PurchaceOrderHeaderStatusEnum", "Status")]
    public partial interface IPurchaseOrderHeaderService : IReadService<PurchaseOrderHeader, PurchaseOrderHeaderSearchObject, PurchaseOrderHeaderAdditionalSearchRequestData>
    {
        [DefaultMethodBehaviour(BehaviourEnum.StateMachineInsert)]
        PurchaseOrderHeader Insert(PurchaseOrderHeaderInsertRequest request);
        [DefaultMethodBehaviour(BehaviourEnum.StateMachineUpdate)]
        PurchaseOrderHeader Approve(int id, PurchaseOrderHeaderApproveRequest request);
        [DefaultMethodBehaviour(BehaviourEnum.StateMachineUpdate)]
        PurchaseOrderHeader Pending(int id, PurchaseOrderHeaderPendingRequest request);
        [DefaultMethodBehaviour(BehaviourEnum.StateMachineUpdate)]
        PurchaseOrderHeader Reject(int id, PurchaseOrderHeaderRejectRequest request);
        [DefaultMethodBehaviour(BehaviourEnum.StateMachineUpdate)]
        PurchaseOrderHeader Complete(int id, PurchaseOrderHeaderCompleteRequest request);
    }
```


