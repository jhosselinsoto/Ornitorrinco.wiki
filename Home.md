#include <iostream>
using namespace std;

class Mamifero {
public:
    virtual void amamantar() const = 0;
    virtual ~Mamifero() {}
};

class AnimalOviparo {
public:
    virtual void ponerHuevo() const = 0;
    virtual ~AnimalOviparo() {}
};

class AnimalAcuatico {
public:
    virtual void nadar() const = 0;
    virtual ~AnimalAcuatico() {}
};

class Ornitorrinco : public Mamifero, public AnimalOviparo, public AnimalAcuatico {
public:
    void amamantar() const override {
        cout << "El ornitorrinco amamanta a sus crías." << endl;
    }

    void ponerHuevo() const override {
        cout << "El ornitorrinco pone huevos." << endl;
    }

    void nadar() const override {
        cout << "El ornitorrinco nada ágilmente en el agua." << endl;
    }
};

int main() {
    Ornitorrinco perry;
    perry.amamantar();
    perry.ponerHuevo();
    perry.nadar();
    
    cout << "Jhosselin Alexis Soto - CodeCraft" << endl;
    return 0;
}

