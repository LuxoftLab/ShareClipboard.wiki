

    The case labels are in the same column as the switch
    Every case must have a break (or return) statement at the end or a comment to indicate that there’s intentionally no break, unless another case follows immediately.

            switch (myEnum) {
            case Value1:
                doSomething();
                break;
            case Value2:
            case Value3:
                doSomethingElse();
                // fall through
            default:
                defaultHandling();
                break;
            }

