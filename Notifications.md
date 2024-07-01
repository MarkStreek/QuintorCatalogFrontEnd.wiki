The application has a notification system. The notification system is used to inform the user about certain actions. For example, when a user adds a new device, the user will receive a notification that the device has been added successfully. Or when a user tries to borrow a device, the user will receive a notification that the borrow request has been sent. But also, when a user tries to borrow a device that is already borrowed, the user will receive a notification that the borrow request has been denied.

The notification works easy:
   
```javascript
const [message, setMessage] = useState(null);

    function Notification({ message }) {
        const messageClass = isError ? "bg-red-500" : "bg-green-500";
        return (
            <div className="styling...">
                <div className="styling...">
                    <div className="styling...">
                        {isError ? <ExclamationIcon /> : <CheckCircleIcon />}
                    </div>
                    <div className="styling...">
                        <p className="styling...">
                            {message}
                        </p>
                    </div>
                    <div className="styling...">
                        <button className="styling...">
                            <XIcon />
                        </button>
                    </div>
                </div>
            </div>
        );
    }
```

You define this Notification component in a function. And use a state to set the message. When you're fetching some information to the back end, you could simply update the state like following:

```javascript
if (response.ok) {
   setIsError(false);
} else {
   setIsError(true);
}
setMessage(response.message);

// Turn the message to null after 5 seconds
setTimeout(() => {
   setMessage(null);
}, 4000);
```

Please note that the back end uses a fixed pattern in returning messages. Errors and success messages are returned in a fixed format. The front end uses this format to determine if the message is an error or a success message.

After 4 seconds, the message will be set to null.