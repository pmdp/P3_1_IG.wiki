Welcome to the P3_1_IG wiki!

//Prototipo
void drawGrid(int size, int cellSize);


se le llama con:
drawGrid(200,4);

void drawGrid(int size, int cellSize) {
	int numCells = size / cellSize;
	PV3D* p1 = new PV3D(size / 2, 0, size / 2, 1);
	PV3D* p2 = new PV3D(size / 2, 0, -size / 2, 1);
	glBegin(GL_LINES);
		glColor3f(0, 0, 1);
		for (int j = 0; j <= numCells; j++) {
			glVertex3f(p1->getX(), 0, p1->getZ());
			glVertex3f(p2->getX(), 0, p2->getZ());
			p1->setX(p1->getX() - cellSize);
			p2->setX(p2->getX() - cellSize);
		}
		p1->setX(size / 2);
		p1->setZ(size / 2);
		p2->setX(-size / 2);
		p2->setZ(size / 2);
		for (int j = 0; j <= numCells; j++) {
			glVertex3f(p1->getX(), 0, p1->getZ());
			glVertex3f(p2->getX(), 0, p2->getZ());
			p1->setZ(p1->getZ() - cellSize);
			p2->setZ(p2->getZ() - cellSize);
	}
	glEnd();
}