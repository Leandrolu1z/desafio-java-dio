# desafio-java-dio
Desafio orientado a objeto Java 
📁 model/Imprimivel.java
package model;

public interface Imprimivel {
    void imprimirExtrato();
}📁 model/Cliente.java
package model;

public class Cliente {
    private String nome;
    private String cpf;

    public Cliente(String nome, String cpf) {
        this.nome = nome;
        this.cpf = cpf;
    }

    public String getNome() {
        return nome;
    }

    public String getCpf() {
        return cpf;
    }
}📁 model/Conta.java

👉 Abstração + Encapsulamento

package model;

public abstract class Conta implements Imprimivel {

    private String numero;
    private double saldo;
    private Cliente cliente;

    public Conta(String numero, Cliente cliente, double saldoInicial) {
        this.numero = numero;
        this.cliente = cliente;
        this.saldo = saldoInicial;
    }

    public String getNumero() {
        return numero;
    }

    public double getSaldo() {
        return saldo;
    }

    protected void setSaldo(double saldo) {
        this.saldo = saldo;
    }

    public Cliente getCliente() {
        return cliente;
    }

    public void depositar(double valor) {
        if (valor > 0) {
            saldo += valor;
        }
    }

    public abstract void sacar(double valor);
}

📁 model/ContaCorrente.java

👉 Herança + Polimorfismo

package model;

public class ContaCorrente extends Conta {

    private double limite;

    public ContaCorrente(String numero, Cliente cliente, double saldoInicial, double limite) {
        super(numero, cliente, saldoInicial);
        this.limite = limite;
    }

    @Override
    public void sacar(double valor) {
        if (valor <= getSaldo() + limite) {
            setSaldo(getSaldo() - valor);
        }
    }

    @Override
    public void imprimirExtrato() {
        System.out.println("=== Extrato Conta Corrente ===");
        System.out.println("Cliente: " + getCliente().getNome());
        System.out.println("Saldo: " + getSaldo());
        System.out.println("=============================");
    }
}

📁 model/ContaPoupanca.java

👉 Herança + Polimorfismo

package model;

public class ContaPoupanca extends Conta {

    public ContaPoupanca(String numero, Cliente cliente, double saldoInicial) {
        super(numero, cliente, saldoInicial);
    }

    @Override
    public void sacar(double valor) {
        if (valor <= getSaldo()) {
            setSaldo(getSaldo() - valor);
        }
    }

    @Override
    public void imprimirExtrato() {
        System.out.println("=== Extrato Conta Poupança ===");
        System.out.println("Cliente: " + getCliente().getNome());
        System.out.println("Saldo: " + getSaldo());
        System.out.println("=============================");
    }
}

📁 service/BancoService.java

👉 Regra de negócio

package service;

import model.Conta;

public class BancoService {

    public void transferir(Conta origem, Conta destino, double valor) {
        if (origem.getSaldo() >= valor) {
            origem.sacar(valor);
            destino.depositar(valor);
        }
    }
}

📁 main/Main.java

👉 Classe de execução

package main;

import model.*;
import service.BancoService;

public class Main {

    public static void main(String[] args) {

        Cliente cliente1 = new Cliente("Leandro", "123.456.789-00");
        Cliente cliente2 = new Cliente("Ana", "987.654.321-00");

        Conta cc = new ContaCorrente("001", cliente1, 1000, 500);
        Conta cp = new ContaPoupanca("002", cliente2, 2000);

        BancoService banco = new BancoService();

        cc.depositar(500);
        cc.sacar(1200);

        banco.transferir(cc, cp, 200);

        cc.imprimirExtrato();
        cp.imprimirExtrato();
    }
}

📁 test/ContaTest.java (JUnit 5)

👉 Testes automatizados (diferencial na DIO)

package test;

import model.*;
import service.BancoService;
import org.junit.jupiter.api.Test;
import static org.junit.jupiter.api.Assertions.*;

public class ContaTest {

    @Test
    public void testeDeposito() {
        Cliente cliente = new Cliente("Teste", "000");
        Conta conta = new ContaPoupanca("001", cliente, 1000);

        conta.depositar(500);

        assertEquals(1500, conta.getSaldo());
    }

    @Test
    public void testeTransferencia() {
        Cliente c1 = new Cliente("A", "1");
        Cliente c2 = new Cliente("B", "2");

        Conta origem = new ContaCorrente("001", c1, 1000, 500);
        Conta destino = new ContaPoupanca("002", c2, 500);

        BancoService banco = new BancoService();
        banco.transferir(origem, destino, 300);

        assertEquals(700, origem.getSaldo());
        assertEquals(800, destino.getSaldo());
    }
}
