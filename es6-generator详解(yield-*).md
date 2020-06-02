Generator是一个迭代器生成函数，其返回值是一个迭代器（Iterator），可用于异步调用。

下面代码要编译成功，需要在tsconfig.json中"downlevelIteration": true

next(params) 相当于goto  yield前面

而yield xx相当于goto next前面

``` typescript

interface IResult {
    [key: string]: any;
}

export default class GeneratorTest {

    private *create(result: IResult):Generator<unknown | Promise<unknown>, IResult> {
        let key = (yield "1") as string;
        result[key] = true;
        key = (yield "2") as string;
        result[key] = true;
        return result;
    }

    private *modify(result: IResult): Generator<unknown | Promise<unknown>, IResult> {
        let key = (yield 3) as string;
        result[key] = true;
        key = (yield 4) as string;
        result[key] = true;
        return result;
    }

    private *print(result: IResult): Generator<unknown | Promise<unknown>, IResult> {
        let key = (yield 5) as string;
        result[key] = true;
        return result;
    }

    private *process(): Generator<unknown | Promise<unknown>, IResult> {
        let result: IResult = {};
        result = yield* this.create(result);
        result = yield* this.modify(result);
        result = yield* this.print(result);
        let key = (yield "100") as string
        result[key] = true;
        return result;
    }

    public run() {
        const gen = this.process();
        let result: IteratorResult<unknown> = {
            done: false,
            value: undefined
        };;
        while (true) {
            if (result.done) {
                break;
            }
            result = gen.next(result.value + "a");
            console.log(result.value);
        }
    }
}
```