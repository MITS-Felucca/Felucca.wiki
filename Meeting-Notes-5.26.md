# Tool Type 
In the future, we may create a Tool type enum class
# We should create a Status enum class
# Execution manager
Add a Map: environment variable -> Task object


# Risk
We may meet a risk that flask server inside the container, maybe launched later than the Execution Manager connect to it, which may lead to connection failure.