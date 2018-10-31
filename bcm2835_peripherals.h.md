# bcm2835_peripherals.h

This is the core header of the library which can be used to map and unmap peripherlas directly with the struct `peripheral`.

## struct peripheral

```
typedef struct peripheral {
	unsigned long v_addr;
	unsigned int block_size;
	int mem_fd;
	void *map;
} peripheral;
```

* `v_addr`: This is the virtual address of the peripheral which you want to map
* `block_size`: The size of the block you want to map
* `mem_fd`: The file descriptor of the mapped memory
* `*map`: A pointer to the memory after the mapping

## Functions

* `uint32_t *peripheral_map(peripheral *per)`: This function takes pointer to a `peripheral` and maps it. On **success** it returns the pointer to the base of the mapped address. This address can also can also be obtained from the `*map`of the `peripheral`. When an **error** accurs the function returns `NULL`.
* `void peripheral_unmap(peripheral *per)`: This functions also takes a pointer to a peripheral (must be an already mapped one) and unmaps it

## Example

```
peripheral gpio_peripheral = {GPIO_BASE, GPIO_BLOCK_SIZE, 0, NULL};

if (peripheral_map(&gpio_peripheral) == NULL) {
		return NULL;
}

peripheral_unmap(&gpio_peripheral);
```