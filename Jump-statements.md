

    Do not put ‘else’ after jump statements:

            // Wrong
            if (thisOrThat)
                return;
            else
                somethingElse();
     
            // Correct
            if (thisOrThat)
                return;
            somethingElse();

    Exception: If the code is inherently symmetrical, use of ‘else’ is allowed to visualize that symmetry

