# Node:

    def __init__(self, key: int, info=None, tag=None, weight=None, pos=None):
        """
        constructor - create new node
        @param key - the key of the node
        @param tag - the tag of the node
        @param info - the info of the node
        @param location - the location of the node
        @param weight - the weight of the node
        """

    def createPos(self, pos: tuple):
        """"
        converts a tuple to a string value of the position of the node
        """

    def getKey(self) -> int:
        """"
        get the key of the current node
        """


    def getPosAsString(self) -> str:
        """"
        get the pos as string of the current node
        """

    def getPos(self) -> tuple:
        """"
        get the pos as tuple of the current node
        """


    def getInfo(self) -> str:
        """"
        get the Info of the current node
        """

    def getWeight(self) -> float:
        """"
        get the weight of the current node
        """

    def getTag(self) -> int:
        """"
        get the tag of the current node
        """

    def setInfo(self, info: str):
        """"
        set the info of the current node
        """

    def setWeight(self, weight: float):
        """"
        set the weight of the current node
        """

    def setPos(self, pos: tuple):
        """"
        set the pos of the current node and convert is to string
        """

    def setTag(self, tag: int):
        """"
        set the tag of the current node
        """

    def __cmp__(self, other):
        """
        comparator for node by the weight
        """

