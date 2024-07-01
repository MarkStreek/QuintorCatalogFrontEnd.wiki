For adding a device, a React state is used. The state is realtime updated when the user types in the input fields:

```javascript
// addDevice/index.js

const initialDeviceData = {
        Type: "",
        Merknaam: "",
        Model: "",
        Serienummer: "",
        Factuurnummer: "",
        LocatieNaam: "",
        LocatieStad: "",
        LocatieAdres: "",
        specificaties: []
    };
```

The `initialDeviceData` is the initial state of the device. These fields are used as initial values in the `DeviceData` state.

```javascript
<Input
   key={key}
   size="md"
   type="text"
   variant="bordered"
   label={key}
   value={DeviceData[key]}
   onChange={(e) => setDeviceData({...DeviceData, [key]: e.target.value})}
   className="mt-2 pr-3 pb-0.5 pt-0.5 relative z-0 w-full"
/>
```

The `onChange` function is used to update the state in realtime. The `key` is the key of the object. The `e.target.value` is the value of the input field. The `setDeviceData` function is used to update the state.

*When a user clicks on the add device button the initial state will be used again to reset the state*. This resetting of device state and more states is done in the function called `resetState()`.

#### Add Device - New Specification

All used specifications of devices in the database are retrieved from the database. This is done by the function `getAlreadyUsedSpecs(alreadyUsedSpecs, setAlreadyUsedSpecs)` in `addDevice/index.js`. The alreadyUsedSpecs is a React state were the used specifications are stored. SetAlreadyUsedSpecs is a function to update them. 

Sometimes a user wants to add a new device with a specification that is not in the database yet. In the return of the `addDevice/index.js` file, a comonent is rendered to add a new specification:

```javascript
// addDevice/index.js
<AddNewSpecification
   alreadyUsedSpecs={alreadyUsedSpecs}
   setAlreadyUsedSpecs={setAlreadyUsedSpecs}
   setMessage={setMessage}
   resetState={resetState}
   setIsError={setIsError}
/>
```

- `alreadyUsedSpecs` is the state with all the used specifications
- `setAlreadyUsedSpecs` is the function to update the state
- `setMessage` is the function to set a message
- `resetState` is the function to reset the state
- `setIsError` is the function to set the error state

`<AddNewSpecification />` is a full component that is rendered in the return of the `addDevice/index.js` file. Therefore a fully new section appears on the add device page. The component is defined in the `addDevice/AddNewSpecification.js` file and consists of the following parts:

1. Input type text field to add a new specification name
2. Input type selector to add a new specification type
   1. Text
   2. Number
   3. Date
   4. Boolean
   5. Time
3. Button to add the new specification

When a user clicks on the add button, the new specification will be added to the `deviceData` state and **not** directly into the database. When adding a new device with the newly added specification, the new specification will be added to the database.