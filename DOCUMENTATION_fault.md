On fault injection , added trigger in temp_copy.c
if (state->tick == 16) {
    memcpy(frame.dest, source, 34);
}

Prediciton : The overflow at tick 16 will curropt the memory by causing 34 bytes into a 16 byte buffer and the system will end in a segmentatation fault at tick 1026 as the curropted state will be used later in the simultion not at tick 16 . 

Actual : Result matches with the prediction . 
