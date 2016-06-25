```
# Account
{
    owner: 1, # id of user in uis system
    points_amount: 100,
    creation_date: '',
    transactions: [ instances of Transaction ],
    applications: [ instances of Application ],
    orders: [ instances of Order ]
}

# Transaction
{
    id: 123,
    amount: 100,
    amount_to_spend: 100,
    receiving_date: '',
    expiration_date: '',
    status: '', # active/expired/spent
}

# Application
{
    _id: 123,
    author: 1, # id of user in uis system,
    type: '', # personal/group
    personal: {
        work: {
            activity: instance of Activity,
            amount: 1, # null for permanent activity
            total_price: 100
        }
    },
    group: {
        work: [
            {
                actor: 1, # if of user in uis system
                activity: instance of Activity,
                amount: 1, # null for permanent
                total_price: 100
            }
        ]
    },
    files: [
        {
            _id: 123,
            filename: 'asd.jpg',
            type: 'image/jpeg'
        }
    ],
    commentary: '',
    status: '', # in_process/rejected/approved/rework
    creation_date: ''
}

# Order

{
    account: 'account id',
    items: [ instances of Item ],
    total_price: 100
}
# Activity

{
    _id: '',
    title: '',
    type: '', # hourly/quantity/permanent
    category: instance of Category,
    price: 100 # price for one hour, for permanent action or for one action
}

# Category

{
    _id: '',
    title: ''
}

# Approved_apps

{
    token: ''
}

# Administrator

{
    user: 1 # id of user in uis system
}

# Item

{
    name: '',
    category: 'instance of ItemCategory',
    description: '',
    quantity: 1,
    price: 100
}

# ItemCategory

{
    title: ''
}

