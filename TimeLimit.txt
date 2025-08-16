// Limiting the duration of a JS function

// Interrupt a function that is running longer than it should
function withTimeout(fn, timeout) {
    return (...args) => {
        return Promise.race([
            fn(...args),
            new Promise((_, reject) => 
                setTimeout(() => reject(new Error("Timeout exceeded")), timeout)
            )
        ])
    }
};
// Example of a function that runs longer than 3 seconds
async function longTask() {
    return new Promise(resolve => setTimeout(() => resolve("Completed"), 5000));
};
// Using the Breaker
withTimeout(longTask, 3000)
.then(console.log)
.catch(console.error);