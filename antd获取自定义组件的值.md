比如自定义组件是这个 <MyComponent />
```javascript
class MyComponent extends PureComponent {
    constructor(){
        super();
        this.state = {
            receiverList: [],// 受控属性
        }
    }


    onReceiverChange = receiverList => {
        this.setState({ receiverList });


        // 用于Form的回调
        if (this.props.onChange) {
          this.props.onChange(receiverList);
        }
    }


    render() {
        const receiverList = this.state.receiverList;


        return (
            <Input onChange={this.onReceiverChange} value={receiverList}/>
        );
    }
}
```
Form中这样写就好：
```javascript
...
<Form>
    <Form.Item>
    {getFieldDecorator('receiverList', {
        rules: [{
            required: true,
            message: 'Please input name!',
        }],
    })(
          <Receiver receiverList />
    )}
    </Form.Item>
</Form>
```
receiverList就是自定义组件中的受控属性。现在自定义组件中的受控属性已经赋值给了form.receiverList，也可以受Form的rule控制了，是不是很棒~