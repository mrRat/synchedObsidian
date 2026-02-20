Apps can be stopped implicitly by os.
components have following lifecycle:
created -> started -> resumed <-> paused -> stopped -> destroyed

developer should implement callbacks for these states